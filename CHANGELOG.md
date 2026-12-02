# Changelog

All notable changes to candor-java are recorded here. Format loosely follows
[Keep a Changelog](https://keepachangelog.com/); candor-java is pre-1.0, so minor versions may
include behavioural changes (always in the soundness-increasing direction — the §4 trust contract).
**⚠ marks a verdict-affecting change** — a gate/guard/report that was green may read differently
after upgrading; review policies and regenerate baselines with the new build. **A PATCH release can and
routinely does change gate verdicts — read every ⚠ entry before bumping a pin.**

## Unreleased

## [0.44.3] — 2026-12-01

- jbang catalog points at the published `v0.44.3` jar.
- Version alignment with the 0.44.3 family patch (candor-rust's disclosure-only hedge lanes). No behaviour change in candor-java.


## [0.44.2] — 2026-11-30

- jbang catalog points at the published `v0.44.2` jar.
- Version alignment with the 0.44.2 family patch (the rust R2121 consumer-hedge fix and the swift R2094 floor-hedge fix). No behaviour change in candor-java.


## [0.44.1] — 2026-11-28

- jbang catalog points at the published `v0.44.1` jar.
- Version alignment with the 0.44.1 family patch (the rust and swift floor lanes and the swift no-execution fix). No behaviour change in candor-java.

## [0.44.0] — 2026-11-28

- jbang catalog points at the published `v0.44.0` jar.
- **Declares spec ⟨0.44⟩.** The SPEC §4 `dispatchesOn` clarification matches what candor-java already does (PART 92 `c14_supertrait_member` passes); no behaviour change. Docs and the jbang catalog description name 0.44.

## [0.43.0] — 2026-11-19

- jbang catalog points at the published `v0.43.0` jar.

- **Declares spec ⟨0.43⟩.** The new SPEC §2 clause (a chained row and a curated entry that answer one call are unioned) is what candor-java already does (R685); no behaviour change. Docs and the jbang catalog description name 0.43.

## [0.42.0] — 2026-11-12

- jbang catalog points at the 0.42.0 jar.

- **⚠ A JDK body that stringifies the ELEMENTS of an array argument now charges each element's `toString` (SOUNDNESS R1705).**
  `"%s".formatted(o)`, `MessageFormat.format("{0}", o)`, `ps.printf("%s", o)`, `new Formatter().format("%s", o)`,
  `Arrays.toString/deepToString(new Object[]{o})`, and a logger's varargs call (`LOG.info("{} {} {}", a, b, c)`, which compiles
  to one `Object[]`) read ABSENT over an effectful `toString`, even with an exact `new` producer in the same body, on 0.41.3
  and main alike (executed: each read a file); only `String.format` had a route. The derived JDK site table already named these
  calls (`N[] toString`); the engine now reads it: a local varargs pack's stored values are decided as a `String.format` operand
  is, an array held elsewhere by its stored or declared element type, and this body's own `Object` parameter packed into such an
  array (or into `Objects.hash`/`Arrays.hashCode`) is a contract its callers are charged by what they pass, as for
  `String.valueOf(p)`. A formatter's `%h` `hashCode` line is not used as a contract (a `%s` never runs it). `CANDOR_R1705=0` is
  the measurement arm.

- **⚠ A gate run under a result-moving JVM system property now refuses (exit 2), and the report names the property (SPEC ⟨0.42⟩
  §3.4 "the class binds the effect, not the channel"; SOUNDNESS R1645).** `candor.r1078`, `candor.r1461`, `candor.r1461.wide`,
  `candor.frameworkReach` and `candor.frameworkPure` change what this engine reports, and one `System.getProperty` read cannot tell
  `java -D…` from `JAVA_TOOL_OPTIONS`, `JDK_JAVA_OPTIONS`, `_JAVA_OPTIONS`, a start script's options or the umbrella's
  `CANDOR_JAVA_OPTS`. Measured on 0.41.3: `-Dcandor.r1078=off` takes one input from 2,882 functions to 2,889 and
  `-Dcandor.r1461=off` changes the bytes, neither carrying `switches`. Now each is registered through `Env` (`propertySwitchRead`,
  and the lazy `propertyOptIn` for the class every verb loads), named as the engine reads it (`candor.r1078`, no `-D`, no value),
  and refused over by every rule the variables already obey; `CANDOR_R1461` beside `-Dcandor.r1461` names both. All five are
  registered rather than retired: three are read by the κ-table derivation (`soundness/kappa_table/derive.sh`), and retiring a
  documented spelling would turn a user's `-D` into a silent no-op. `candor.frameworkPure` supplies a path, but the file REPLACES
  the engine's own pure table, so it changes how the engine reasons about the same inputs: a measurement arm, in scope. A scan
  under none of them is byte-identical to before. `EnvLintTest` now also fails on `getProperty`, `Boolean.getBoolean`,
  `Integer.getInteger`, `Long.getLong`, `getProperties`, `setProperty`, `getInputArguments` and a computed name; the JDK-own host
  properties (`java.io.tmpdir`, the native-image marker) go through `Env.hostProperty`, which refuses a `candor.` name.
- **⚠ A consumer class that implements a framework interface is charged the callback that interface's DEFAULT body makes on it
  (SOUNDNESS R1574).** spring 6.1.10's `AutoProxyRegistrar.registerBeanDefinitions(metadata, registry)` calls
  `metadata.getAnnotationTypes()`, a default of `AnnotationMetadata` that calls back `this.getAnnotations()`. A consumer
  `Cb implements AnnotationMetadata` overriding only `getAnnotations()` with an env read (EXECUTED, one read) read `['Log']`,
  and `deny Env` exited 0: the R1573 join asked only the class's framework SUPERCLASS (`Object`), and the framework table
  had no callback lines for interfaces. The table now carries them as a separate `Y` kind (2,512 lines; every `T` line
  decodes identically), and the direct, parameter (`p<i>:`) and dispatch-key (`D`) joins and `I.super.m()` ask the
  interfaces a project class implements through project types, unioned with the superclass and priced apart from existing
  edges, so it only adds. `deny Env` 0 -> 1 on six executed spring fixtures; unique-named pure twins and an own-override
  control stay 0. Kill switch `CANDOR_R1574=0`.
- **⚠ A gate run under a result-moving environment variable now refuses (exit 2), and the report names the variable (SPEC ⟨0.42⟩
  §2 `switches`, §3.4, §3.3 cause (e); SOUNDNESS R1634).** Twenty `CANDOR_*` variables change what this engine reports: the kill
  switches for closed defects (`CANDOR_R1304=0`, `CANDOR_R1565=0`, `CANDOR_D1=0`, …, where `=0` is SET and `=1` or unset is the
  default), and four measurement modes (`CANDOR_R1201_FLOOR`, `CANDOR_R1217_TOP=cha`, `CANDOR_R1461_WIDE`,
  `CANDOR_SITE_FALLBACK`). Measured on 0.41.3, `CANDOR_R1304=0` removes the producer row `convlib.ArrayConverter.toString`, every
  top-level key of the report stays byte-equal, and a chained consumer's `deny Fs app.App.c_call` goes from exit 1 to exit 0.
  Now: the report carries `"switches": [ "<NAME>", … ]` (names only, code-point sorted, omitted when empty, so a scan under no
  switch is byte-identical to before) for each switch that was SET and CONSULTED by the run, `spec` is not changed, and a gate
  evaluated under one — in its own environment, or over a report that carries the key — answers the §3.1 refusal document
  (`ok: false`, `refused: true`, no `violations`, `switches`, a `reason` that says to unset them) at exit 2. A refused
  `scan --policy` still writes its report. `gate --report`, `unverified`, `fix-gate` and `whatif` refuse over a report carrying
  `switches` (`--strict` or not); `fix` is not bound. A chained dependency report that carries `switches` gets a stderr advisory and
  the verdict gains `switchedDependencies` (ordered by package); the exit is untouched. `gate --report` chains no dependency, so
  the key cannot appear on that route. **A switch is read where its logic runs, never at process start:** `gate --report` in an
  environment holding a scan-time switch judges a clean report as it would without it. Every environment read now goes through
  one class (`Env`); `EnvLintTest` is a javac-AST lint that fails on any `System.getenv` or environment enumeration elsewhere (a
  literal or computed name, a static initialiser, a method reference, a reflective route), shown failing on 21 seeded spellings
  and on a shipped file with one read appended. **A cache is never primed by a switched run:** `CANDOR_REFRESH` stored the
  per-class results of a run that had consulted a switch, and the next run with the variable unset replayed them into a report
  that named nothing; such a run now stores nothing. No variable is documented; a harness that attributes a change to one fix by
  switching it off does so on the report route (`--json`), where this is disclosure and nothing refuses.
- **⚠ A consumer object handed to a framework method is now charged the callback its INHERITED framework body makes
  on it (SOUNDNESS R1573).** commons-validator's `Form.addField(Field f)` runs `f.getKey()`, and `Field.getKey` runs
  `this.generateKey()` → `this.isIndexed()`. A `Cb extends Field` that overrides only `isIndexed()` with an env read
  runs that read (executed), but `new Form().addField(c)` read pure and the consumer had no row. joda's
  `PeriodConverter.setInto(c, ..)` behaved the same way through the inherited `MutablePeriod.setPeriod` → `this.setValues`.
  The direct `c.getKey()` was already charged (R1511). The joins for a member dispatched on an argument (the table's
  `p<i>:` entries) and for a consumer-implementable member (`D` keys, R1565) looked only for a project BODY of that
  member, so a class that inherits it and overrides only the callback was skipped. Such a class now gets the same
  `this`-callback closure a direct call gets, looked up under its nearest framework superclass. This is a resolution:
  `deny Env` goes from 0 to 1 on both executed cases and on intermediate-class, abstract-consumer,
  declared-as-framework-type and first-hop variants, and every pure twin stays 0. It only ADDS. The new edges are
  fanned out on their own, so they can never turn an existing edge into a broad `Unknown`. `CANDOR_R1573=0` is the
  measurement arm.
- **⚠ A framework call whose body dispatches on an object the consumer supplies is now charged the consumer's
  implementer (SOUNDNESS R1565, R1569).** joda's `PreciseDurationField.hashCode` runs `getType().hashCode()`, ehcache's
  `EventListenerWrapper.hashCode`/`equals` run `listener.hashCode()`/`equals`, jakarta.mail's `FromTerm.hashCode` hashes
  its `Address`, the `Period` family hashes the `DurationFieldType`s of a `PeriodType` built through its protected
  constructor, and spring-data-mongodb's `AggregationSpELExpression.toDocument(ctx)` wraps `ctx` into a context it
  creates and calls `ctx.getReference(..)`. A consumer class whose override reads a file runs that read (executed, 15
  members), and since the framework table's 2026-11-07 regeneration the call read pure: `deny Fs Unknown` exited 1 on
  0.40.18 (a stale `U` line) and 0 on main. The table's scan sees each framework jar alone, so SOUNDNESS R1299's
  closed-world bound resolved those receivers to the jar's own pure implementers. The table gains `D` lines (with `E`/`K`
  number tables): per member, the consumer-implementable members its body dispatches on, from the scan's own
  `dispatchesOn` closed over its `calls`. The consumer joins its own implementers of each, as it joins a chained row's
  `dispatchesOn`, and also looks a project receiver up under the framework INTERFACES it implements (an inherited
  default body). A resolution: on all 15 executed cases `deny Fs` now exits 1, unchained and chained, and on three more
  shapes that were silent on 0.40.18 and main too (executed): an interface default (`AutowireCandidateResolver`), a
  decorator that calls `super.m()` and its delegate's `m()` (dbunit's `ConditionalSetBiValueComparer.toString`), and an
  implementer in ANOTHER surveyed jar (spring-session's `HttpSession` adapter running the consumer's `Session`). A
  consumer that implements none of the members reads as before. The closure is taken per receiver bound and does not
  charge a parameter (or an element of one) the caller fills with its own object (`new`, a lambda, a constant, an enum),
  so a consumer implementer on a path that cannot run is not charged (executed: spring's own
  `BridgeMethodResolver` callback; spring-web's `EscapedErrors`, which is not a `BindingResult`, at 11 `BindingResult` callers). Additive. `CANDOR_R1565=0` switches the
  join off (a measurement arm). The hedge table grows 26.2 MB -> 36.7 MB. R1299's closed-world bound for a project scan
  is unchanged.

- **⚠ A scope no longer matches inside an overload's parameter list (SOUNDNESS R1548, R1549).** An overloaded method whose
  parameter simple names collide is spelled with fully-qualified parameter types, `bank.Bank.pay(ua.user.User)`, and scope
  matching split that whole name on `.`/`$`, so the parameter types became path segments. `only app -> user` therefore
  PERMITTED a call to `bank.Bank.pay(ua.user.User)` (a file write in `bank`, which the rule does not permit) and exited 0
  "no violations"; it now exits 1. In the other direction `deny Fs User`, `pure user`, and a `forbid`/`only`/`allow ... in`
  scope naming a parameter type bit a function that merely takes that type; they no longer do. The parameter list now stays
  ONE segment, so a scope spelled with it (`bank.Bank.pay(ua.user.User)`) still selects exactly that overload, `pay` still
  prefix-matches it, and `bank`, `bank.Bank` and `deny Fs bank` match as before. Applies to the scan route and `gate --report`.

- **⚠ A call that runs a framework body on a project object is now charged the project overrides that body calls back
  (SOUNDNESS R1511).** `class CbPeriod extends org.joda.time.base.BasePeriod` overriding `getValue(int)` with a file read:
  `p.hashCode()`, `p.getValues()` and `p.equals(q)` run joda's `AbstractPeriod` bodies, which call `this.getValue(i)`
  (executed: the file is read 8 times per call), and the caller had no row — unchained, and chained wherever the callback
  is a concrete member. `DateTimeComparator.equals(o)` runs the ARGUMENT's `getLowerLimit()` and was silent the same way.
  The framework table gains `T` lines (with `L`/`M` number tables): per member of a surveyed class, the overridable
  members its body calls back on its own receiver (as a graph, so a member the project overrides is joined and not walked
  through) and on its own parameters. The consumer joins its own overrides of those, for the concrete project classes the
  receiver or argument can be. A resolution: up to the CHA bound the override's real effect is charged; past it the call
  discloses `Unknown[dispatch]`. Additive. `CANDOR_R1511=0` switches it off (a measurement arm). A chained NON-framework
  dependency's template method is not covered (SOUNDNESS R1512).

- **⚠ A call through a dependency type now reaches the project's own override when the project class gets to that type
  only through a dependency class (SOUNDNESS R1509).** `class BadPeriod extends org.joda.time.base.BasePeriod` is a
  `ReadablePeriod` only because joda's `BasePeriod` is, and this scan's CHA never filed it there: `p.hashCode()` on a
  `ReadablePeriod`, over a `hashCode` that reads a file, had no row (chained and unchained) once the framework table's
  `A ReadablePeriod.hashCode` hedge was withdrawn on 2026-11-07, and `p.getValue(0)` on a `ReadablePeriod` or
  `AbstractPeriod`, and any chained non-framework dependency's interface member, were already silent in 0.41.3. The walk
  past the scan reads a chained hierarchy sidecar, else the framework table's new `H` lines (each surveyed class's direct
  supertypes, 29,159 lines; no other table line moved), else the class path, and joins the project bodies it reaches.
  Additive: no edge or disclosure is withdrawn. `CANDOR_R1509=0` switches it off (a measurement arm). A dispatch on a
  JDK-owned type or a language runtime's own library type (`scala/`, `kotlin/`, `groovy/`, `org/codehaus/groovy/`) is
  not joined, and stays the residual named in SOUNDNESS R1510.

- **⚠ Nine Spring members charged by an owner-wide rule they never perform now read as the table discloses them
  (SOUNDNESS R1478).** `RedisTemplate.bound{Geo,List,Set,Stream,Value,ZSet}Ops` read `Db`,
  `CassandraTemplate.getTableName`/`setApplicationContext` read `Db`, and `new RabbitTemplate(...)` read `Net`, at every
  consumer call. Executed with spied driver handles and a connect-logging SecurityManager, none of them touches a driver or
  opens a connection; the same objects' `get()`/`size()`/`add()`, `count()`/`truncate()` and `convertAndSend()` do. At a
  consumer's call (table on) the rule now yields to the framework table, so these calls read `Unknown` (the member's U/C line:
  `dispatch:` the hedged member) instead of the effect, and the later call on the returned handle keeps its charge.
  `deny Db`/`deny Net` go 1→0 on a unit that only makes these calls; `deny Unknown` stays red there. A listed member the table
  has no line for keeps the rule. The table itself does not change: library bodies keep the rule's charge, because removing
  it from the classifier instead was measured moving seven spring-rabbit rows off `Net`, two of them real (logback/log4j2
  `AmqpAppender.setUpExchangeDeclaration()` declares the exchange on the wire when the connection factory already holds a
  connection). Not changed: `boundHashOps` (its table row reaches `Db` through the `RedisOperations` rule), the no-arg
  `RabbitTemplate()` (table row `Net` through `initDefaultStrategies`), and the Spring AI observation getters. Surveying
  spring-aop, spring-expression and micrometer was measured and is not part of this change: it clears none of these members.
- **⚠ A proven-pure getter is no longer charged its owner's rule only because the type it returns is hedged (SOUNDNESS
  R1476).** The return-type guard on the `P` list kept a name rule's charge on a pure getter whenever any abstract member of
  the returned type was hedged; since the R1471 entry below hedges every implementer that carries `Unknown`, it put `Net` back
  on `RestTemplate.getUriTemplateHandler()` (spring-web's `DefaultRestClientBuilder.getUriBuilderFactory` read `[Net,
  Unknown]` with `incomplete: Net`). The guard now keeps the charge only where the hidden later call can perform the rule's
  effect: a surveyed implementer reaches it, or reaches code outside the surveyed jars and the JDK, or there is no surveyed
  implementer. The later call still reports `Unknown[dispatch:...]`. 5 `P` lines return (`RestTemplate.getUriTemplateHandler`,
  commons-beanutils `ResultSetIterator.getDynaClass`, Redisson `JCache.getCodec`, two Couchbase repository
  `getEntityInformation`); executed, none of the later calls reaches a driver or opens a connection. Kept, and pinned by a
  test: `KafkaTemplate.getProducerFactory()` (the producer it creates connects, inside kafka-clients). Not restored:
  `ReactiveMongoTemplate.createCollectionPreparer`, whose preparer calls the unsurveyed Mongo driver. The same change
  resolves a final `Enum`/`Object` method a surveyed class inherits as a JDK call rather than an unfollowable dispatch
  (R1479); no table line moves through that part.
- **⚠ The framework table no longer charges a rule's effect as a stand-in for a dispatch it cannot follow; it discloses the
  dispatch instead (SOUNDNESS R1468, the R1052 step-5a stand-in).** Where a framework body's closure called a proven-pure
  (`P`) member and also reached a dispatch the generator cannot follow, the generator put back the owner-wide name rule's
  effect (a REST client -> `Net`, a model SDK -> `Llm`/`Net`, a data template -> `Db`) as a stand-in for the hidden call.
  `new RestTemplate()` was charged `Net` that way; executed on two major versions of the library, it opens no connection.
  The stand-in is now kept only where a surveyed implementer of the unfollowable dispatch carries the same effect (and a
  model request whose body is charged `Net` keeps its `Llm` label). Executed: `RabbitMessagingTemplate.receiveAndConvert`
  connects and stays `Net`. Elsewhere the member gets a new `C` hedge line, and a call to it reports
  `Unknown[dispatch:<the member the table could not follow>]` (e.g. `com.fasterxml.jackson.databind.Module.setupModule`
  for the REST client constructor). 75 (member, effect) charges are removed from the table (Net 33, Llm 22, Db 20), each
  member now disclosed (39 `C` lines, 14 `U` lines); 25 stand-ins are kept. On a probe that calls every affected member
  directly against published 0.41.3: `deny Net` 1 -> 0 on 10 members, `deny Db` 1 -> 0 on 12, `deny Llm` unchanged, and
  each of those 22 gains a new `Unknown` reason on the same call; `deny Unknown` 0 -> 1 on 33. The 452-jar corpus never
  calls these members (0 changed rows beyond the R1471 entry below).
- **The framework tables stop dropping a hedge when an implementer reads wider than exactly `Unknown` (R1471).** The weekly
  `derive.sh --check` had been red since 0.40.15: `implementersUnvouched` and the cross-jar `O` test vouched for a body only
  when its `inferred` set was exactly `[Unknown]`, so once the dispatch closure widened a body to
  `[Clock, Fs, Log, Rand, Unknown]` (direct `[]`) the abstract member lost its `A` line while its concrete implementers kept
  their `U` -- a call through `ehcache`'s `Serializer.read(ByteBuffer)` or `Store.clear()` read silent. A compiler-generated
  bridge (no report row) now carries what the body it forwards to carries, which restores mongodb's
  `Replacement.toDocumentExpression`. Tables regenerated with `soundness/kappa_table/derive.sh`; against the published 0.41.3
  over the 452-jar corpus 183 rows newly carry `Unknown` (0.011% of 1,669,927 analysed units), 0 rows removed, one pure
  getter (`DefaultRestClientBuilder.getUriBuilderFactory`) newly charged `Net` by a name rule because two `P` lines were
  re-derived away. New `soundness/kappa_table/check.sh` is the weekly gate: same verdict as `derive.sh --check`, but the
  whole drift is listed (the old output was `diff | head -20` and died on SIGPIPE).

### Changed

- A red violation on a unit keyed by POSITION that no `accept` line can cover (a lambda its creator returns, stores in a
  field or puts in a collection; an anonymous or local class) now says why, on stderr, from both the gate and
  `candor accepts` (text and `--json` runs alike): it names the creating function when the engine knows it (from the
  lambda's own name, or the call graph; it says so when it does not), and gives the remedies that work — move the body
  into a named method and accept that, or run it where it is created — and that accepting a function it calls does not
  cover it. Text only: no verdict, exit code, report byte, `accepts` plan document or accept-matching changes (the
  `accepts --json` plan shape is unchanged). A lambda passed straight into a call, which the enclosing `accept`
  covers, gets no note, and a policy with no `accept` line prints nothing new. The old `accepts` positional wording
  ("give it a NAME") is replaced for these rows. A lambda red only because its creating function is not accepted now
  gets the exact line to accept for that function (or, when the creator has no violation row of its own, the
  extract-to-a-named-method remedy) instead of "give it a NAME".

## [0.41.3] — 2026-11-06

- **jbang catalog points at the 0.41.3 jar.**

- **⚠ A dispatch over a JDK collection type no longer charges a project implementor whose type argument cannot match
  the receiver's; it discloses `Unknown[dispatch:<owner>.<member>]` on that site instead (SOUNDNESS R1461).**
  `for (Integer x : Collection<Integer>)` used to be charged the `Fs` of the program's only `Iterator<Span>`, because
  class-hierarchy analysis over `Iterator.next()` reaches every project implementor whatever its element type. The edge
  cannot simply be dropped: generics are not enforced by the JVM, and a raw `iterator()` override or an unchecked
  `(Collection)` upcast really does run that implementor (executed). The bare charge is ALSO lost where the wrong-type
  edge was the only thing covering a real one: a `for (String s : list)` over a project `AbstractList<String>` whose
  `get` writes, where the list arrives as a `List<String>` parameter or field. That write runs through
  `AbstractList$Itr.next`, which the engine does not edge at a JDK-typed receiver (R1462's residual). The argument
  contract still charges a caller that passes the project list, and the iterating function now reads `Unknown`. So the
  edge is replaced by the disclosure where the
  class files PROVE both of these: the receiver's declared type argument (from the `LocalVariableTypeTable`, the method
  or field `Signature`, or a call's generic return type such as `c.iterator()` over a `Collection<Integer>`), and the
  implementor's. Both must be resolved classes, and neither may be a subtype of the other. Anything not resolved that
  way keeps today's edge: raw types, missing signatures, wildcards, type variables, `Object`, casts and dependency
  classes. The disclosure is decided after the fixpoint, and only where the demoted body carries something the site
  lacks (an effect, any `Unknown`, or an `invisible` package). Where the body carried `Unknown`, the site also carries
  one reason per reason class the body reached (`reflect`, `callback`, `native`, …), so a reason-scoped
  `deny Unknown[reflect]` that failed before still fails. "Raw types keep the edge" means raw DECLARATIONS: a raw value
  stored into a generic local is judged by the local's declared type.

  **Scope.** The owners covered are `java.lang.Iterable` and the `java.util` types that reach `Iterable`, `Map`,
  `Iterator` or `Map.Entry`. Other generic JDK owners keep their edges: `java.util.function`, `java.util.concurrent`,
  `Enumeration`, `Spliterator`.

  **Pinned JDK facts.** The JDK's generic signatures come from a new pinned index, `candor/jdk-generics.idx.gz`, built
  by `soundness/jdk_index/derive.sh`. The jar and the native image therefore give the same answer.

  **What moves.** A bare `deny <E>` (without `Unknown`) on such a site, and on its callers, goes from failing to
  passing. This is the price of the hedge. `deny <E> Unknown` keeps failing on every one of them.

  **Measured against published 0.41.1 over 452 corpus jars:**
  - 5,374 rows lose a concrete effect (8,740 row/effect pairs). Every one carries the new `Unknown` and reaches a site
    whose demoted body carried that effect.
  - 0 `deny <E> Unknown` gates move.
  - 794 rows newly carry `Unknown`; 499 of them were pure.
  - The two false bare-`deny Log` failures that the R1462 entry below measured (kafka `KerberosShortNamer.shortName`,
    `AddPartitionsToTxnTopic.toString`) return to their 0.41.1 verdict.

  `-Dcandor.r1461=off` or `CANDOR_R1461=off` restores the previous edges.

## [0.41.2] — 2026-11-05

- **jbang catalog points at the 0.41.2 jar.**

- **⚠ A for-each over a project `AbstractList` (or a project `AbstractMap`'s `keySet()`/`values()`) runs the project's
  overrides, and the report now says so (SOUNDNESS R1462).** `AbstractList.iterator()` returns an `Itr` whose `next()`
  calls the list's own `get(int)`; the JDK site table recorded only what the acquiring member's body runs, so it had no
  line for `iterator`, `listIterator`, `subList`, `spliterator`, `keySet`, `values` and their siblings, and the iterating
  function read pure over an executed file write. The table now names the hooks of a returned object built over `this`.
  Separately, the argument contract resolved a JDK re-entry SET to its first member only (`it.hasNext()` over a project
  list whose `size()` writes was charged its pure `get`); it now takes every member. ADDS concrete edges only. The function that calls `iterator()`/`values()`/… is charged what the returned view can run (over-approximate in time: iterating `values()` is charged an overridden `clear`). Corpus: 1,727 rows newly concrete, 0 removed. Residual:
  a `java.util`-typed receiver with no caller-visible allocation (a field, a call result) still takes no re-entry —
  the call-target round 2 ruling on CHA over a JDK owner.
  **Measured cost, against published 0.41.1 over 452 corpus jars:** 1,727 rows newly concrete, 0 removed, no gate 1→0. An
  independent audit found every one of the 26 re-entry roots genuine, but about 1,409 of those rows (≈80%) receive the new `Log`
  only through the pre-existing class-hierarchy fan-out at `List`/`Collection.iterator()` (SOUNDNESS R1461), which reaches a
  library's sole `iterator()` declarer whatever the receiver's element type. 1,408 of them already carried `Unknown`, so only a bare
  `deny Log` (without `Unknown`) can newly fail; 2 such false failures were measured. Narrowing that fan-out is R1461's own work.
- **The report records the JDK it ran on, and the baseline guard, `diff` and `gains` warn when two reports come from different major JDKs.** `candor.toolchain` used to be the JDK the engine was BUILT with (always `jdk-21`), so a scan on 17 claimed 21; it is now the running JDK (`jdk-17`, `jdk-21`; SPEC 2.1 already names this field). A mismatch prints one stderr line with the remedy (use the JDK the baseline was recorded on, or re-record it). It is a warning only: no verdict, JSON field or exit code moves. A report with no `jdk-N` toolchain (older or another engine) is not compared and does not warn. Output on a matching JDK is byte-identical.

## [0.41.1] — 2026-11-04

- **jbang catalog points at the 0.41.1 jar.**

- `accept` (SPEC 6.2 nested-unit rule): a lambda inside an OVERLOADED method or constructor now rides its enclosing entry (SOUNDNESS R1469). The enclosing unit is reported with its parameter list and javac's lambda name does not say which overload, so the overload is the one whose call-graph edge reaches the lambda; an entry on an overload that does not enclose it covers nothing, and the subset conditions are unchanged. A lambda the enclosing method only stores stays red.
- `candor path`: the source step no longer reads as "source @ <first line>"; it says the charge is somewhere in the function's body (function declared @ loc) and that the report records no per-call locator (SOUNDNESS R1468(b), reporting only; naming the call needs a per-call locator in the report).

- `candor accepts` with no report: refuses with the two commands that work (record the current scan with `--no-baseline --json`, then `accepts --report` it) and says why the config's `baseline` is not used unasked (it is the previous scan, not what CI gates). The policy already came from `.candor/config`.
- `candor accepts`: every violation the proposal leaves red now carries its reason and remedy on stderr (positional key such as an anonymous class, `(hash, fn)` twin, unwritable name, `Unknown` with no reason class, ambiguous entry).
- `--no-baseline --json <file>` is a recording run: it exits 0 on policy violations (still printed, still in `--gate-json` as `ok:false`) so a recording step under `set -e` survives; exit 2 arms are unchanged and `candor gate --report <file>` exits 1 on them.

## [0.41.0] — 2026-11-03

- **jbang catalog points at the 0.41.0 jar.**

- **`--help` lists `accepts`** (in the verb block and under ALL ACTIONS). The verb existed but the help, which conformance PART 43 derives
  its verb matrix from, did not name it (SPEC §3.3: `--help` MUST list what the binary accepts).

- **`accepts` proposes nothing for an `exceeded` entry whose `Unknown` row carries no reason class (SPEC §6.2 ⟨0.41⟩, PART 106 q33).**
  It used to write the comment `exceeded (adds )` and the replacement line `Unknown[]`, which the gate does not honour (a
  second red run). The line is kept as it is and stderr says the row's classes are not carried.

- **`accepts` — refresh or adopt `accept` lines as a PROPOSED policy (SPEC §6.2 ⟨0.41⟩, PART 106).**
  `candor accepts [--report <locator>] [--policy <file>] [--json] [--adopt --because <reason>]` prints the policy with
  stale `accept` lines deleted, over-wide accepted entries narrowed to the rows they accepted, an `exceeded` entry left
  as written with a `# candor-accepts: exceeded (adds …) — REPLACE the line above with: …` comment, and — only under
  `--adopt --because` — one appended line per violation no entry names, carrying YOUR reason. It writes no file (stdout,
  or the plan with `--json`; summary on stderr) and can only accept less: every fact comes from this engine's own gate
  over the same bytes, and the proposal is gated again to report `after`. An incomplete analysis, a refusal or an empty
  policy is exit 2 with no proposal (the empty-policy message names the shell-redirect trap). `--strict`, any other flag,
  and `accept` written as a verb are exit-2 usage errors; the last names `accepts`. No existing verb's output changes.

- **`accept` follow-ups (SPEC §6.2 ⟨0.41⟩, PART 105 r33/r34/r34b).** `accepted` is carried on an exit-1 verdict that is also incomplete (only an exit-2 document omits it). `unverified` over an accepted violation carries `accepted: [fn…]` and omits `ok` instead of asserting `ok: false`. `fix-gate` carries a stale entry as `staleAccepts`, `ok: false`, and `--strict` exits 1.

- **`accept` lines for KNOWN policy violations (SPEC §6.2 ⟨0.41⟩, reference engine; the declared `spec` stays
  ⟨0.40⟩ until the family floor moves).** `accept <fn> <Effect>… for <rule tokens> because <reason>` takes ONE
  named row out of `violations` and lists it in a new `accepted` verdict key (statuses `accepted`, `exceeded`,
  `ambiguous`, `unjudged`). A row is accepted only when the entry names the producing rule LINE (by its raw
  tokens), the unit's exact `fn` (no prefix, no descriptor folding), and covers every effect of the row (an
  `Unknown` only under an explicit `Unknown[class,…]` containing the row's `reasonClass`). Anything this engine
  cannot read exactly stays red: a malformed line is ignored and listed in `ignored`; a positional key (a javac
  `lambda$m$N`, an anonymous or local class `C$1`) is refused — accept the enclosing method and its entry also
  covers the lambda it calls, but only when the same entry accepts the enclosing row in the same run and the
  lambda's effects are a subset; `(hash, fn)` twins are accepted by neither; `allow` and `only` lines cannot be
  accepted. A STALE entry is a new violation, `AS-EFF-012` (exit 1), whose message names the policy line and says
  to delete it; an entry whose function now does more prints what changed and what to do. The human channel
  prints `N violation(s) accepted by policy; M new` on every run that accepted anything. An all-accepted run
  beside an unevaluated rule or an incomplete analysis exits 2, and `unverified` no longer calls a layer
  PROVABLY clean while an accepted violation is in it. Without `accept` lines every verdict, report and exit code
  is byte-identical (42 fixture/policy tuples across scan, `gate --report`, `unverified` and `fix-gate`).
  Pinned by conformance PART 105.

- **The baseline-regeneration remedy now names a command that runs.** Every refusal that said
  `candor <target> --json <baseline>` (stale build, no provenance header, unparseable, absent, AS-EFF-005
  re-record) printed a command the engine itself refused: with the baseline wired by `CANDOR_BASELINE` or
  `.candor/config`, `--json` named the guard's own input (exit 2, nothing written), and any other sink still
  exited 2 against a stale baseline. New `--no-baseline --json <file>` records a baseline without running the
  regression guard (stderr says it was skipped; it needs `--json <file>`, else exit 2). All remedy strings now
  print it; `smoke.sh` extracts each printed command from the real refusal and RUNS it.

## [0.40.18] — 2026-10-31

- **`jbang-catalog.json` points at the v0.40.18 jar.**

- ⚠ **The JDK site table: which overridable members a JDK body runs is derived from the JDK's own bytecode
  (call-target round 2; SOUNDNESS R1242, R1406, R1441, R32, R1235, R1300, R1305).** `soundness/jdk_index/JdkSiteGen`
  summarises every public JDK member, as seen from the receiver class it runs on, into `jdk-sites.idx.gz` (the nine
  pinned Temurin 17/21/25 images; `derive.sh --check` reproduces it, `JdkIndexPinTest` pins it): the overridable
  members its body invokes on `this` and on each argument, with guards naming the defaults it followed. `JdkSites`
  reads it wherever a hand table stood. Newly charged, executed in the call-target matrix: a project subclass of a
  collection skeleton (`AbstractList.contains` runs its `get`/`size`, `AbstractCollection.toString` its `iterator`,
  `AbstractMap.get` its `entrySet`), a `Thread` subclass's `run` from `start()`, serialization's private
  `writeObject`, `new ArrayList<>(c)` running `c.toArray()`, a `super.m()` into a JDK body. **No longer charged:** a
  provided `java.io` overload the receiver overrides (`skip` no longer re-enters `read` — SOUNDNESS R1441, the xz
  `SeekableInputStream` `Unknown`s), and R32's by-name edges to every `read*`/`write*` of a stream hierarchy for a
  call that runs one of them (an `in.read()` is not an `in.read(byte[])`; `new BufferedReader(..).readLine()` is not a
  project `BufferedReader` subclass's `read`). **Deleted:** the R1235/R1300 driving-member table, R32's by-name receiver
  table, R1305's 82-row `THROWABLE_CTOR_TOSTRING`, the JDK clauses of `isToStringSink`. Matrix (published 0.40.17 →
  this): 0 transitions toward silence, SILENT 1,330 → 949. A sidecar-less `invokeinterface` on a dependency type now
  takes P6's `invisible` like `invokevirtual`. `CANDOR_SITE_FALLBACK=A|B` (off; measurement only) prices the proposal's
  disclosure fallback.
- **A call on a JDK stream decorator over a delegate the caller does not name now reads `Unknown`** (the S6 floor):
  `new DataInputStream(in).readUnsignedByte()`, a field-held `dis.readInt()`, `new BufferedReader(new
  InputStreamReader(in)).readLine()` run the delegate's `read`, and the delegate can be a project stream. They read pure
  on 0.40.17, where some CALLERS were charged only through R32's by-name edges to the caller's own stream class, which
  never ran there (commons-compress `ArchiveStreamFactory.createArchiveInputStream`, tomcat `PEMFile`). `deny Unknown`
  goes 0 → 1 on such a unit where some project override of the delegate base carries an effect the unit lacks — also for
  a decorator body running on a project subclass (`super.readLine()` from a `BufferedReader` subclass); a
  delegate built in place from JDK streams, or `System.in/out/err`, stays clean. The decorators are derived (every public
  JDK stream class with a constructor taking a stream). `CANDOR_R1201_FLOOR` without `S6` turns it off.
- **`ObjectOutputStream.writeObject` is no longer a `toString` sink**: the derivation read
  `sun.io.serialization.extendedDebugInfo` (off unless set) as its default, so its debug-only `obj.toString()` does not
  charge every project `toString` of a serialized value (hibernate `CollectionEntry.serialize` had gained
  Clock/Db/Fs/Net/Rand through 57 bodies in this round's candidate; 0.40.17 never had that edge).

## [0.40.17] — 2026-10-25

- **`jbang-catalog.json` points at the v0.40.17 jar.**

- ⚠ **One call-target entry point for dependency-typed receivers (call-target round 1; SOUNDNESS R1412, R1413,
  R1379, R1377, R1333).** "Which bodies can run here?" for a receiver declared as a dependency type was answered by
  separate walks, and the implicit sinks (string concatenation, `valueOf`, `append`, `format`, `println`, a cause
  constructor, collection key operations, sort) walked only UP the dependency's hierarchy. They now ask one class,
  `CallTargets`, which also walks DOWN into the dependency's subtypes and joins the consumer's own overriders of an
  inherited `Object` member. Newly charged or disclosed, all executed in the call-target matrix: an implicit sink on a
  dependency-typed value whose override is a dependency subclass (64 cells, one-tree charged, chained silent on
  0.40.16); a consumer subclass overriding an `Object` member it inherits from a dependency class; an `Object` member
  on a dependency interface receiver; the past-bound reading for a parameter receiver. The R1378 retarget walk and the
  sink's up-only `nearestDepFn` branch are deleted. A chained report read without its hierarchy sidecar now adds
  `invisible: [pkg]` to a caller whose walk starts from one of its types, instead of reading pure (P6). Corpus
  (304 chained dependencies, against 0.40.16): 0 rows removed, 0 concrete charges added, 2 rows gain `Unknown`
  (xz `SeekableInputStream`, a pre-existing R32 site-table imprecision, R1441). The call-target matrix is committed as
  `soundness/calltarget/` (one command, not in CI), with a LOC ratchet in `ci/loc-ratchet.py`.

## [0.40.16] — 2026-10-24

- **`jbang-catalog.json` points at the v0.40.16 jar.**
- ⚠ **A chained `toString`/`hashCode`/`equals`/`compareTo` on a dependency class that INHERITS the member takes the
  override walk too** (SOUNDNESS R1378). A dependency class that does not declare `toString` inherits Object's, so
  javac spells `p.toString()` as `invokevirtual java/lang/Object.toString`, and R1360's walk — which runs for an owner a
  dependency declares — never saw the site: `go(dep.P p) { return p.toString(); }` over thirteen overrides, one
  reading the environment, read ABSENT, `deny Env Unknown` 0 where the one-tree scan reads 1 (v0.40.14, v0.40.15;
  executed). The receiver's DECLARED type is the dependency's class, which §4's MAY does not cover, so the walk now
  runs from it, under R1360's bound and rule: `[Unknown]{dispatch:dep.P.toString}` = one-tree. Kill switch:
  `CANDOR_R1378=0`.

- **R1336's count only resolves a site when it can be answered; where it cannot, the dependency's own union entry
  decides** (SPEC PART 30 P6: degrading a sidecar may only widen a disclosure). The first cut fell back to the override
  ROWS when the paired call-graph sidecar was missing, unpaired, unreadable or incomplete, so a broad site unioned
  instead of hedging: deleting an optional file made the chained verdict MORE resolved. Now the sidecar counts only
  when it is the report's stem sibling and its key set reproduces the report's ⟨0.21⟩ `analyzed` manifest (count and
  digest — true of all 304 corpus dependencies); the count is an interval (decided subtypes .. plus undecided ones,
  the hierarchy bounding it), and only an interval straddling the bound is unanswerable. There the verdict is the
  owner's union entry when it has one (a broad union's hedge, a narrow union's effects, a pure narrow union stays
  pure — PART 92 c3_pure_only), and otherwise the rows unioned beside a `dispatch:` hedge. An overloaded owner's bare
  qual is undecided, not "declares nothing". An unreadable sidecar no longer fails the run; it is unanswerable, with
  a note. Executed fixture (fxP6; `Sub0.parse` writes the file it is handed), cells `deny Fs` / `deny Unknown` /
  `deny Fs Unknown`, sidecar present / deleted / half its keys dropped / unparseable / unpaired: concrete owner, 13
  subtypes, 1 charged — 8cb94c8–aa5c880 `011 / 101 / 101 / exit 2 / 011`, this build `011 / 111 / 111 / 111 / 111`;
  abstract owner, 13 subtypes — `011` in every arm (the union entry's hedge); concrete owner, 13 pure — `011` in
  every arm (8cb94c8: `000` degraded); narrow pure union (abstract, 3 pure) — `000` in every arm; 6 subtypes —
  `101` in every arm. A sixth arm drops ONLY pure units' keys (the case a dependency-row test cannot see): this build
  `111` / `011` on the two 13-subtype concrete shapes, aa5c880 `101` / `000`. An owner's own-key `dispatch:` hedge is
  taken as the producer's verdict only when the owner has one member of that name (from the sidecar, or from the
  row's own disambiguated qual): `dispatch:` carries no descriptor, and log4j's real `LogEventPatternConverter
  .format(Object, StringBuilder)` body hedges its call to the other overload. **Corpus (v0.40.15 → this build,
  chained 304 entries, every sidecar paired):** the change is visible only through overloaded owners — 2,401 walked
  sites have undecided subtypes, 218 are unanswerable (184 rows unioned beside a hedge, 34 decided by a synthetic union
  entry). Against aa5c880: 18 rows change, 16 in reasons only; 2 lose concrete effects (commons-math3
  `AbstractUnivariateStatistic.evaluate` `Rand`; h2-mvstore `BasicDataType.write` `Clock, Fs, Rand`), each following
  the dependency's own union entry for that descriptor, each keeping `Unknown`, each absent from the published
  one-tree scan; h2-mvstore `BasicDataType` also loses 2 `incomplete` values with them. Standalone: byte-identical.
  Two boundary shapes found in review (Fable REVIEW3) are closed: (F1) an own-key `dispatch:` hedge stands in for
  the union only where a paired, complete sidecar covers the owner and every dependency ancestor and shows no overload
  on any of them — an overload declared on an ANCESTOR left the owner's qual bare, and with the sidecar deleted W's
  `Fs` was dropped (`deny Fs` 0 against 1 present, 1 one-tree); (F2) the bound counts the owner's own body only when it
  has one (in-scan `declaresConcrete`), read from the producer's synthetic union entry or pure-union key — an
  abstract member with exactly 12 declaring subtypes hedged with the sidecar present where the one-tree scan and the
  producer's NARROW union do not (tomcat-embed-el `ELResolver.getCommonPropertyType`, a pure union, hedged). Executed
  fixtures `ovl2`, `x12-0`, `x12-1`: present = deleted = keys-dropped = pure-dropped = unparseable = unpaired =
  one-tree in every one. A report with ⟨0.21⟩ `unanalyzed` units grants no sidecar coverage (its unanalysed types
  cannot show their declarations; SOUNDNESS R1371, census reach 0). `CANDOR_R1336=0` is the UNANSWERABLE arm, not
  v0.40.15's row count. **The three overload/coverage decisions are now ONE rule** (`depLineState`: every type on the
  owner's line — chained, project or JDK — must be read, none may declare the name under another descriptor, and at
  most one dependency declaration's descriptor may be unknown, then only with no other dependency declaration beside
  it). It decides both whether a subtype's bare qual counts and whether an own-key hedge stands in for the union. It
  closes Fable REVIEW4 F3 (the ancestor in its own report, its hierarchy or call-graph sidecar deleted: `deny Fs` 1 →
  0) and two shapes the family fixture found beyond it: an overload SPLIT across classes (`A.format(String)` a pure
  body, `P.format(Object)`), and a producer's foreign union entry keyed under an ancestor for a member that ancestor
  never declared (only real rows count as evidence). Executed family fixture: overload on the owner / the ancestor /
  split / nowhere × ancestor in the same or its own report × each call-graph sidecar deleted or unpaired and the
  ancestor's whole report deleted — present equals one-tree in all 8 layouts, every degraded arm charges everything
  present does. NOT closed, pre-existing on v0.40.15 identically: deleting the OWNER's hierarchy sidecar leaves no walk
  at all (`[Unknown]` where present reads `[Fs, Unknown]`; an absent row where present hedges) — **shipping knowingly as
  SOUNDNESS R1377**: the state is detectable (a report with rows for types no hierarchy sidecar lists), the union-entry
  fallback cannot close it for a pure concrete owner (nothing is published under the key), and the INCOMPLETE /
  `invisible: [pkg]` path is the mechanism to evaluate. A bare qual is now undecided beside ANY other declaration of
  the name on the line, a PLATFORM one included (Fable REVIEW5 CARVE-A, the family's 9th layout: `P extends Thread {
  run(int) }`, thirteen `run(int)` subtypes and W's `run()` writing a file — the bare `run` read as `run()`, every
  subtype counted, and W's `Fs` was dropped with the sidecar PRESENT, against one-tree and v0.40.15; now `[Fs,
  Unknown]`, wider than one-tree, never narrower). A wrongly CLEAN line counts EVERY bare subtype, not one, which is
  why the case is closed rather than carried. **SOUNDNESS R1372** (boundary residuals, present = degraded, reasoned):
  a pure concrete owner body whose nearest published entry is an ancestor's synthetic union counts no owner body, and
  a pure-only default method with a body likewise — each under-counts by one at exactly 12.

- ⚠ **A chained `toString`/`hashCode`/`equals`/`compareTo` on a dependency's own class is bounded like every other
  member** (SOUNDNESS R1360, SPEC §4 ⟨0.40⟩). The consumer's walk down a dependency class's subclasses returned
  NOTHING past the 12-implementor bound for the §4 Object protocol, so `go(dep.Node n) { return n.toString(); }`
  over 13 overrides that read the environment read ABSENT: `deny Env`, `deny Unknown` and `deny Env Unknown` all
  exited 0 (v0.40.14 and v0.40.15), where the one-tree scan of the same code hedges. Executed: `go(new N0())` prints
  $HOME. §4's MAY covers a receiver typed by the root type itself; this walk only runs for a receiver typed by a
  class the dependency declares. Now: under the bound the overrides are unioned as before; past it the site reads
  `Unknown[dispatch:<owner>.<member>]` where some override is charged, and stays pure where every override is
  (the in-scan floor's rule). The count is R1336's (overriding subtypes). Kill switch: `CANDOR_R1360=0`.
  **Measured against v0.40.15, chained census (304 entries):** the protocol hedges at 48 sites in 36 consumer units
  of 20 jars; the absent-row shape itself does not occur in the census (every reached unit already carried
  `Unknown`), so no `deny Unknown` cell moves. It changes 23 rows: every new `dispatch:` reason is on a site the walk
  hedged (23/23). The trade: 23 concrete `deny E` cells go 1 → 0 in 5 rows — bouncycastle `ASN1Primitive.hashCode`
  ×4 (bc-fips, bc-fips-debug, bcprov, debugger-app) and jgit `TreeFilter.toString` — each where v0.40.15 unioned
  ≤12 effectful override rows over more than 12 overriding subtypes; each row keeps `Unknown` with the hedge on the
  lost site, and every lost cell is absent from both one-tree scans. Plus 11 class cells (`indirect` 5, `reflect` 4,
  `native` 2) on those rows and on guava/curator-shaded `CharMatcher.toString`, and the dropped overrides' surfaces:
  `incomplete` 10 values (bouncycastle `ASN1Primitive` ×3 jars, 3 each; jgit `TreeFilter` 1), `netClass` 3
  (`ASN1Primitive` ×3) and `paths` 1 (debugger-app `ASN1Primitive`), each unit keeping `Unknown` on the lost site.
  Standalone: byte-identical reports.
  **Shipping knowingly (pre-existing on v0.40.15):** an override whose row is `[]` with only `invisible` reads as pure
  — past the bound because the in-scan floor does the same (SOUNDNESS R1361), and under it because a chained consumer
  does not inherit a dependency row's `invisible` (SOUNDNESS R1362).

- ⚠ **PROVISIONAL — rides on a SPEC §3.1 clause under revision (a write-time merged union entry's `unknownWhy` is not
  direct-only; the code implements its rules 1–2: contributors' classes on the merged row, scan route seeded before
  propagation).** **A write-time merged union entry carries its contributors' reasons, and both gate routes read
  them** (D1; SOUNDNESS R1330, R1338). The producer merges an interface's implementers into a real row claiming the
  same hash (a default method, a kept abstract member). The merge carried the implementers' EFFECTS, `Unknown`
  included, but only a BROAD merge's own `dispatch:` hedge as a reason; a narrow merge's `Unknown` arrived with no
  account. Every reader then made one up: a chained consumer's `dep:` catch-all read it as `unresolved` (R1330 — 38
  consumer cells on v0.40.15), and the producer's own scan route read the merged unit as `unresolved` while
  `gate --report` refused the narrowed rule. Separately, the broad hedge the row did carry reached an exact
  `I.super.m()` caller on `gate --report` only (R1338: `deny Unknown[dispatch] p.Ex.call` scan 0 / report 1). The
  merge now carries each contributor's transitive classes (R1239's projection, as for a union entry), and the scan
  route's class fixpoint is seeded with the written reasons before propagation. Executed fixture (`r1330`:
  `RPlug.init` reads $HOME by reflection, the default writes the file): the merged row now reads `reflect`, the
  chained consumer reads `{reflect}` where v0.40.15 read `{reflect, unresolved}`, and every narrowed policy is
  byte-equal on both routes (v0.40.15: 6 of 7 policies differed on that producer). The cost, the same on both
  routes: an exact caller of a merged default that already carries `Unknown` gains the merge's CLASS (never its
  effect) — `PShape.plain` reads `reflect`, `Ex.call` reads `dispatch`. Kill switch: `CANDOR_D1=0`.
  **Measured against v0.40.15 (JDK 21).** Standalone, 452 jars: `inferred` CHANGED 0, ADDED 0, REMOVED 0; 6,837
  merged rows in 165 jars change `unknownWhy` only, no field loses a value. Producer gate over the 161 jars that
  merge, one policy of five narrowed `deny Unknown[…]` rules: `scan --policy` and `gate --report` differed on 152
  jars, now on 2 (guava and curator's shaded guava — 211 units, the same 211 on v0.40.15, a separate pre-existing
  mechanism); `gate --report` refused 760 rule evaluations over reasonless merged rows, now 0; of 2,713 merged units
  the scan route read as implicitly `unresolved`, 2,238 now carry their contributors' classes and 475 keep
  `unresolved` (a contributor's framework `dep:` hedge — see below). The cost, scan route: 238 non-merged units in 9 jars
  (0.014% of 1,669,927 analysed) gain a class through an exact edge into a merged row — `reflect` 232,
  `indirect` 88, `unresolved` 24 cells; scala-library ×2 is 184 of them. Chained, 304 entries: 2,038 consumer cells
  lose `unresolved` — the REMOVING direction for a reason class, accounted for removal by removal: the `dep:`
  catch-all the consumer synthesised for a merged row's unaccounted `Unknown` is gone because the row now carries
  its contributors' classes (stripping them from the report brings it back); no consumer violation is left
  classless (16,170 of 16,170 carry a class in both arms); ~2,020 of the units gain nothing because the true classes
  were already there. 0 effects move from D1. The 475 merged units that keep `unresolved` keep it TRULY: their
  contributors' own reason is a framework `dep:` hedge on an off-jar call (e.g. amqp-client `AMQChannel`'s
  `dep:com.fasterxml.jackson.databind.ObjectMapper.readValue`), for which `unresolved` is the right class.

- ⚠ **A chained call on a dependency class member hedges by the number of overriding SUBTYPES, not override ROWS**
  (SOUNDNESS R1336, SPEC §4 bounded CHA). The consumer's walk down a dependency's subclasses unions their overrides
  up to the 12-implementor bound and past it reads `Unknown[dispatch:…]`. It counted the overrides that published
  a ROW, and a pure override publishes none (§2 rule 3), so the verdict followed the producer's precision rather
  than the hierarchy: zookeeper's `CliCommand.parse` has 23 overriding subtypes; v0.40.14 published 1 effectful
  row (the consumer unioned `Fs, Log, Net`) and v0.40.15 published 21 (it hedged), for one unchanged jar. The
  count now comes from the dependency's call-graph sidecar, which keys every analysed unit, pure ones included;
  that is what the in-scan bound counts, and the chained answer now matches the one-tree scan of the same code.
  Executed fixture: 13 overriding subtypes, one writes the file — v0.40.15 reads `deny Fs` 1 or 0 depending on
  whether the producer names its pure overrides (`CANDOR_R1304`); this build reads 0 with `deny Fs Unknown` 1 in
  both. Under the bound (6 subtypes) the union is kept in every arm. zookeeper `C_CliCommand`: `Unknown`
  {dispatch} whether chained on the v0.40.14 or v0.40.15 report, so the trade v0.40.15 named is now the rule,
  not a side effect. **Cost, chained census, against v0.40.15:** 39 concrete `deny <E> <unit>` cells go 1 → 0 in
  20 consumer units of 19 jars (groovy `MetaProperty` ×2, jackson `JsonSerializer` ×2, lettuce `CommandOutput`
  ×2, log4j `Filter`/`AbstractFilter`, bouncycastle `ECFieldElement` ×4, …); every unit keeps `Unknown`
  {dispatch}. **The licence is the per-row site match**: every lost effect came from a v0.40.15 union at a site
  that this build hedges, and the row's `dispatch:` reason names exactly that owner and member (20/20 rows). That
  every lost cell is also absent from the published one-tree scan is a convergence control (the published engine
  already hedges this shape in-scan), not the licence. The same trade also moves, on the same rows: 26 reason-class
  cells (`reflect` 14, `indirect` 11, `native` 1 — the dropped overrides' classes; each unit keeps `Unknown`
  {dispatch}), and the dropped overrides' surfaces — `incomplete` 9 values, `netClass` 5 (`unknown-host`), `paths`
  2 (curator shaded `Ordering`, groovy `MetaProperty` ×2, lettuce `CommandOutput` ×2, jgit `RevFilter`, scala
  `Function0`). This supersedes R869's rule that kept the row-priced union beside the hedge (jackson
  `StdScalarSerializer.serialize`), in every arm. Where the count cannot be answered, see the next entry. The bound
  still adds one for the owner's own body, so an ABSTRACT owner member hedges at 12 declaring subtypes where in-scan
  unions (pre-existing). `CANDOR_R1336=0` reads no sidecar, which is the unanswerable state below — it cannot make a
  verdict more resolved than the sidecar does.

## [0.40.15] — 2026-10-22

- **`jbang-catalog.json` points at the v0.40.15 jar.**
- ⚠ **A JDK `Throwable` constructor's cause that is the body's own JDK-typed parameter is decided by what each caller
  passes** (R1337). `CliException(Throwable c) { super(c); }` was charged the `toString`/`getMessage` of EVERY project
  throwable (CHA over `java/lang/Throwable` at the R1305 site), and every caller inherited those charges whatever it
  passed: zookeeper's `new CliParseException(parseEx)`, whose commons-cli cause no project override can run on,
  charged 20 `CliCommand.parse` overrides `Fs, Log, Net`. Executed: a `java.text.ParseException` cause wrote nothing
  and read `Fs`. Each caller is now resolved by its own argument (one project body charged; a WIDE type disclosed; a
  foreign type nothing). The body itself is disclosed `Unknown[dispatch:java.lang.Object.toString]` where some
  override carries an effect or an `Unknown` it lacks. A project-typed cause keeps its precise charge, through every
  hop. Measured against v0.40.14 on the 452-jar census: the lost (unit, effect) set is unchanged (414, the same
  pairs). Against the held stack: 517 concrete charges in 209 rows of 18 jars become `Unknown`, and none of those
  charges existed in v0.40.14. Chained (304 entries): 5 consumer rows lose a concrete effect only the stack had, and
  each keeps `Unknown`.
- **Shipping knowingly in this release — named so a pin bump reads them first:**
  - **A resolution traded for a hedge, chained** (SOUNDNESS R1331/R1336): zookeeper `C_CliCommand.dispatch`.
    `deny Fs|Log|Net` on that unit goes 1 → 0 against v0.40.14; `deny Net Unknown` holds 1. 3 cells.
    `CliCommand.parse` now has 21 overrides that are not pure, over the 12-target bound, so the consumer hedges
    (`dispatch:…CliCommand.parse`). v0.40.14 counted only the ONE override row that had an effect, and unioned it.
    The consumer's bound counts override ROWS rather than overriding subtypes (R1336), so it flips with producer
    precision. R1337 removes the fabricated concrete charges but not the count: the overrides keep `Unknown`.
  - **A resolution traded for a hedge, standalone**: 14 netty-common rows (`*ObjectHashMap$KeySet.retainAll` ×5,
    `DefaultPromise.toStringBuilder`, `SingleThreadEventExecutor.removeTask`, `DefaultPriorityQueue`/
    `PriorityQueue` `priorityChanged`/`remove`/`removeTyped` ×7) lose `Env`/`Fs` (and `Log` on `retainAll`) while
    keeping `Unknown` with a dispatch reason.
  - **A false reason class, chained** (R1330): 38 consumer cells gain `unresolved`, so `deny Unknown[unresolved]`
    goes 0 → 1, where the consumer reaches a merged default-method row whose `Unknown` came only from the merge. An
    over-report.
  - **A route inequality, present in v0.40.14 too** (R1338): an exact `I.super.m()` caller of a BROAD-merged default
    method reads `dispatch` on `gate --report` and not on `scan --policy`. Fixture: `deny Unknown[dispatch]
    p.Ex.call`, scan 0 / report 1 on both jars. An over-report on the report route.
  - **R1337's residue**: a caller handing a foreign cause through a JDK-typed parameter now reads `Unknown`, the
    helper's disclosure, where it is really pure (e.g. zookeeper `LsCommand.parse`). An over-report, in place of the
    fabricated concrete charge.
- **A chained call through an interface member whose dependency row is a merged DEFAULT method carries the
  overrides' reasons** (R1327, SPEC §6.2). The producer merges an interface's implementers into its default
  method's row, so the row carries the overrides' effects, but its `unknownWhy` and `calls` are the default
  body's own. A consumer dispatching on that member took the effects and only the default body's reason classes:
  scala-compiler's `TypeClassConstraint.toString` gave its chained callers `dispatch` where an override reads by
  reflection, and `deny Unknown[reflect,unresolved]` read 1 against v0.40.13 and 0 here. The consumer now walks
  down to the overrides' own rows for that shape, as it already did for `invokevirtual`. The row itself is left
  unchanged: adding the reasons there gave an exact `Shape.super.name()` caller the overrides' class on the
  producer's report route only.
- **A chained consumer joining two overloads of one member carries each union entry's own reasons** (R1326,
  SPEC §3.1/§6.2). The union entries of an overloaded member share one `fn`, and the consumer's reason memo was
  keyed by `fn` but seeded with whichever entry it was asked about first, so every sibling got THAT entry's
  reasons in place of its own. Since R1239 gave union entries their contributors' classes, assertj-core's
  `EnumerableAssert.hasSameSizeAs(Iterable)` then `(Object)` kept only the first union's `dispatch` and dropped the
  second's `reflect`/`callback`: `deny Unknown[reflect,unresolved]` read 1 against v0.40.13 and 0 here. The same
  memo charged a caller of ONE overload with its sibling's class. An entry's own reasons are now added on every
  join; only the closure over `calls`, a function of `fn` alone, is memoised.
- ⚠ **A `toString`/`hashCode`/`equals` call on a receiver typed by the package's own abstraction is named in
  `dispatchesOn`** (R1304, SPEC §4 ⟨0.40⟩). This resolves an ambiguity AGAINST the reading this engine shipped: the
  README documented the Object protocol as a pure-exempt dispatch set and `dispatchesOn` never named it, so a
  library formatting a `Converter` field ran the consumer's `Converter` and a chained consumer read pure — `deny Fs`
  0 chained while the same code scanned as one tree read 1. The member is now named under the receiver's declared
  public, non-final project interface or class (both javac spellings: `invokevirtual Object.toString` from javac ≤17,
  `invokeinterface Converter.toString` from 18+), and through a JDK string or hashing sink over such a value. A
  producer report grows (scoped measurement: +0.20% rows, +1.0% bytes); a chained consumer gains its own
  implementors' effects. `compareTo` is unchanged.
- ⚠ **`printStackTrace` charges its cause chain's `toString`, and a JDK re-entry held back at the CHA bound is
  disclosed instead of dropped** (R1306). `printStackTrace` prints every throwable in the cause and suppressed chain;
  the chain's contents are unknown, so the call is a `Throwable.toString` dispatch over an unknown throwable. And where
  more than twelve project classes inherit the JDK `toString` (fifteen exceptions overriding only `getMessage`), the
  re-entry bodies were held out of the CHA answer and `"x" + t`, `t.toString()` and `t.printStackTrace()` read pure;
  the Object floor now weighs them. Executed: `deny Fs Unknown` 0 → 1 for both shapes; pure controls stay 0.
- **The self-gate's `forbid io.poly.candor.model -> io.poly.candor.Policy` rule is green again** (R1307). R1239's lazy
  reason-class accumulator was an anonymous `AbstractMap` whose `get` ran `Policy.scanReasonClassAcc()`; the engine's
  CHA over `Map.get` reached it from `model.Effect.fromSpecName` (whose receiver is a private static final `HashMap`), a
  crossing no execution performs. The accumulator is now a private holder that is not a `Map`. No report changes.
- ⚠ **`new RuntimeException(cause)` charges the cause's `toString`** (R1305). `Throwable(Throwable)` sets
  `detailMessage = cause.toString()`, which for a project exception runs its `getMessage` (R1235), but nothing in the
  caller's bytecode names `toString`, so a wrap over an exception whose `getMessage` wrote a file read absent. The JDK
  constructors that stringify an argument are now a toString sink at exactly that argument — 82 of them, DERIVED from
  the pinned Temurin 17/21/25 images (including `AssertionError(Object)`, i.e. `assert c : detail`); the
  `(String, Throwable)` forms do not stringify and stay pure. Executed: five shapes (a parameter, a local allocation, a
  project `super(cause)`, `UncheckedIOException`, a caught exception) `deny Fs` 0 → 1.
- ⚠ **The Object floor carries an override's `Unknown`, not only its concrete effects** (R1303). Past the CHA bound an
  `equals`/`hashCode`/`toString` dispatch is decided by the Object floor, which disclosed only where some override it
  could run carried a CONCRETE effect the caller lacked — so an override that is itself `Unknown` (a reflective call, an
  Object-typed concat) never reached the caller. Hidden while the site CHA'd over `java/lang/Object`, where some
  unrelated class nearly always carried a concrete effect; R1299 bounded it by the receiver's declared type and 15 units
  read pure over candidates that still carry `Unknown` (ant `MethodHandleCPInfo.toString`, commons-io
  `NotFileFilter.toString`, guice, assertj-db, scala-reflect ×10). The floor is re-decided until nothing new is
  disclosed. Executed: `deny Fs Unknown p.H.toString` 0 → 1 over a field whose reflective subclass wrote a file.
- ⚠ **`e.printStackTrace()` charges the exception's own `toString`/`getMessage` and `getCause`** (R1300). The JDK body
  prints the receiver (`println(this)` → `toString` → `getLocalizedMessage` → `getMessage`) and calls the virtual
  `getCause()`; R1235's table named only `toString`/`getLocalizedMessage`. Executed: four shapes (no-arg, `PrintStream`,
  `PrintWriter`, an overridden `getCause`) wrote a file and read absent; `deny Fs` 0 → 1. A pure `toString` keeps it pure.
- ⚠ **An `Object`-owned call (`x.toString()` where x's type does not declare it) is bounded by x's declared project
  type** (R1299). javac names `java/lang/Object` as the owner in that case, so the dispatch fanned to every project
  class, and since R1235 to every unrelated class's `hashCode`: commons-beanutils `ConverterFacade.toString` /
  `ArrayConverter.toString` were charged Clock/Db/Log/Unknown from classes that are not `Converter`s. An ABSTRACT class
  is also no longer a re-entry target of its own (spring `MethodOverrideCallbackFilter.accept` lost a false Unknown).
  Where the declared type has no candidate at all, the old Object-wide answer and its hedge are kept.
- ⚠ **An `interfaceUnion` entry carrying `Unknown` now carries its contributors' reasons** (R1239, SPEC §3.1 ⟨0.40⟩).
  A union entry published a reason only on a BROAD hedge (`dispatch:`), so a chained consumer read every other union's
  `Unknown` as `dep:` → `unresolved`. It now carries one raw reason per class of its contributors' TRANSITIVE class sets,
  as this engine's own gate resolves them, plus its own hedge; R869 bridge rows (also `interfaceUnion`) carry their
  contributor's the same way. Executed: a consumer whose `go(lib.Sink s)` reaches an implementer that reads the
  environment by reflection went `deny Unknown[reflect] app.Main.go` 0 → **1** and `deny Unknown[unresolved]` 1 → 0,
  on both routes. Spot check (gson, commons-compress, jackson-databind): union rows carrying `Unknown` with a reason
  53 of 286 → 286 of 286; no unit row and no union `inferred` changed.
- ⚠ **`gate --report`: an `interfaceUnion` entry is never a unit of the verdict, and always a contributor to the join**
  (R1223, R1234, SPEC §3.1 ⟨0.40⟩). Three changes, one clause. (1) A union entry is no longer the subject of the
  narrowed-filter answerability test: a reasonless union refused `deny Unknown[native]` at exit 2 where no unit could
  fail it (now exit 0); a REAL caller whose only reason source is that union is still refused. (2) A rule whose only
  matching entries are union entries now rides `zeroMatch` (it was neither evaluated nor disclosed). (3) A union
  published BESIDE a real entry under the same hash (a candor-swift/ts-shaped report) is no longer merged into that
  unit: `deny Env app.B` over a body with no Env goes 1 → 0, while every caller of the key still inherits the union's
  reason classes. The same change stops the two entries' `unknownWhy` overwriting each other (last-wins): a real
  `app.B.m` carrying `reflect:` beside a union carrying `native:` read `deny Unknown[reflect] app.B` and `… app.C`
  (its caller) exit 0; both now exit 1.
- ⚠ **A JDK body that dispatches back into project code now charges the body it runs** (R1235). Executed on JDK 21,
  each of these wrote a file and read absent (`deny Fs` exit 0): `Object.toString()` runs `this.hashCode()`, so a class
  overriding an effectful `hashCode` but not `toString` was pure under `h.toString()`, `"" + h`, `String.valueOf(h)`,
  `append(h)` and `Objects.toString(h)`; `Throwable.toString()` runs `getLocalizedMessage()` → `getMessage()`;
  `Objects.hashCode(p)`/`Objects.equals(p, q)` on a parameter charged only the callers; and a JDK collection or map
  stringified (explicitly, by concat, or through a string sink) runs every element's and value's `toString`. Each is
  now a resolution — the override's own effects, never an `Unknown` — and its controls stay pure (a pure `toString`
  over an effectful `hashCode`, an array stringified). Measured on commons-lang3, joda-time and gson (9,964 analysed
  units): 0 rows gain a concrete effect, 0 lose one, 19 newly carry `Unknown` (the overrides reached are themselves
  `Unknown`, e.g. commons-lang3's `ContextedException.getMessage`), and one interface-union row widens. Not covered:
  the JDK collection SKELETONS (`AbstractList.contains` → `get`, `AbstractCollection` → `iterator`, `AbstractMap` →
  `entrySet`), which run project overrides the same way and still read absent. **Known over-charges in this
  release (SOUNDNESS R1299):** where the bytecode names `java/lang/Object` as the owner of a call on a receiver
  typed by a project abstraction, the edge reaches unrelated classes' `hashCode`/`toString`. On the corpus that is
  7 fabricated charges, e.g. commons-beanutils `ArrayConverter.toString` gaining Clock/Db/Log. These are
  over-reports, not silences, and are fixed in this release (R1299, below).

## [0.40.14] — 2026-10-21

- **`jbang-catalog.json` points at the v0.40.14 jar.**
- ⚠ **A policy file that starts with a UTF-8 byte-order mark has its first rule enforced** (R1224, SPEC §6.2 ⟨0.40⟩,
  the owner's ruling). A U+FEFF at byte offset 0 is now stripped before the file is split into lines; it used to stay
  in the first token, so `\uFEFFdeny Fs` was an unknown rule kind and was ignored. A one-rule BOM'd policy went from
  exit 2 (zero rules) to its real verdict; a multi-rule one now enforces its first rule (exit 0 → 1 where it fires).
  A mark anywhere else — a later line, or a second one after the first — stays a token character, as before.
- **Reason-prefix matching is ASCII case-insensitive under every default locale** (R1263). Under a Turkish default
  locale `NATIVE:`/`DISPATCH:` folded to dotless `ı` and fell to `unresolved`, so `deny Unknown[native]` passed over
  them. Java's own reasons are lowercase; this affected off-case foreign tokens only.
- ⚠ **The AS-EFF-005 baseline guard judges the written report row, the same subject the baseline is** (R1232). The
  baseline is a report, and the writer widens some rows past the classifier's map — an interface/abstract union merged
  into the real entry claiming its hash (a `default` method, a kept bodiless member). The guard compared that report
  against the un-widened map, so a row that gained an effect only through the merge passed: `interface I { default
  void m(){…} }` plus an existing `class C { void m(){ writes a file } }`, then adding `implements I`, moved the
  written `p.I.m` from `[Clock]` to `[Clock, Fs]` — `deny Fs p.I` exited 1 on that run, `CANDOR_BASELINE` exited 0
  (executed: a call through `I.m` wrote the file). Now exit 1 with `` `p.I.m` gained effect { Fs } ``. Only adds
  firings, and only on a row that really gained an effect against the baseline it is compared with; the policy gate
  has read these entries since R682.

## [0.40.13] — 2026-10-19

- **`jbang-catalog.json` points at the v0.40.13 jar.**
- ⚠ **What the producers cannot name is now DISCLOSED by default, not silent** (R1205, R1217; floor classes S4 and S5
  switched on). A direct `equals`/`hashCode`/`toString`/`compareTo` past the twelve-override CHA bound, and a JDK string
  sink's `Object` operand in or past it, whose receiver is an array element, a value a non-final virtual returned, or a
  final field set from a constructor argument, read `deny Fs Unknown` exit 0 over code that wrote a file (executed on
  JDK 21, seven shapes); each now reports `Unknown` wherever some override in the scan carries an effect the method
  does not already report. Never charged. Measured over the 762-entry corpus: 29,290 rows newly carry `Unknown`
  (0.82% of 3,588,929 analysed units; by the new reason 3,629 `toString`, 3,253 `equals`, 3,102 `hashCode`, 62
  `compareTo`, the rest their callers), no concrete effect added or lost, no entry-wide `deny Unknown` verdict moved.
  The generated framework table gains 1,766 rows (1,662 `U`) for the same members as reached from consumer code.
- ⚠ **An `equals`/`hashCode`/`toString`/`compareTo` dispatch is now decided by what PRODUCED the receiver, not by how
  many overrides the scan holds** (R1205, R1217, R1204; each executed on JDK 21). Before, at twelve overrides or fewer
  every override was edged whatever the receiver could be (`static Object HO = new Object(); HO.equals(k)` was charged
  the one effectful `equals` in the tree — a **false `deny Fs` failure**), and past the bound none was, with no
  disclosure (`Object o = factory(); o.hashCode()` over a factory returning an effectful type read pure — a **silent
  under-report**). A JDK string sink over an `Object` operand (`"" + o`, `String.valueOf(o)`, `sb.append(o)`,
  `Objects.toString(o)`, `String.format("%s", o)`) never reached the operand's `toString` at all, in bound or past it
  (R1217, silent), and `Map.entry(k, v)` / `new AbstractMap.SimpleEntry(k, v)` never ran the key's and value's members
  (R1204, silent). The receiver's exact classes are now followed through a `new`, a constant, a lambda, an array, a
  final-typed value, a field whose every write the scan holds, and the return of a statically bound project method;
  each class's own body is edged. Where every producer is known the site is a RESOLUTION (charged, or proven pure);
  where some producer cannot be named the in-bound site keeps its CHA edges as before. Measured over the 762-entry
  corpus against 0.40.12: 225 rows lose a concrete effect and 232 an `Unknown`, every one traced to a dispatch whose
  receiver the bytecode proves cannot run the dropped body (an independent `javap` checker plus a hand read of each
  case it could not decide; 0 violations); 232 rows gain a concrete effect, each through a new edge read by hand as
  genuine. The generated framework table loses 45 `U` rows and gains 8 (e.g. jna `IntegerType.equals`, whose `number`
  field only ever holds a boxed JDK value). R1216's `kj02DirectPure` over-charge is gone; its two field-cell shapes
  (`ks01`, `ks03`) are not this mechanism and remain.
- ⚠ **A sort whose elements the engine cannot trace is now DISCLOSED instead of silent** (R1199, **silent
  under-reports**, each executed on JDK 21 and absent under `deny Fs Unknown` on 0.40.12). Elements known only as
  `Comparable` or `Object` (a factory returning `Comparable`, a `List<Object>` field, a `<T>` sorter's parameter, an
  `Object[]`), a container aliased through a callee that returns it, and a container filled and sorted in different
  methods were all read as "nothing runs". Such a site now reports `Unknown` (`dispatch:java.lang.Comparable.compareTo`)
  where some `compareTo` in the scan carries an effect the sorting method does not already report, and its callers
  inherit it. A static type that bounds the elements (`String[]`, a `List<String>` local) is read instead. Two shapes are
  now CHARGED rather than disclosed: a callee that returns the container it was handed is the same container at that
  call, and a generic class's `Set<V>` return is read through its receiver's type (`Graph<Node>` gives `Node`). The
  generated framework table gains 2 `U` rows (dbunit `PrimaryKeyFilter$PkTableMap.add/addAll`). The `equals`/`hashCode`
  counterpart (an element known only as `Object`, hashed) is closed by R1201, below.
- ⚠ **Twenty-two JDK equality/hashing calls now charge the project `equals`/`hashCode` they run** (R1203, **silent
  under-reports**, each executed on JDK 21 with an exact project key whose members wrote a file, and absent under
  `deny Fs Unknown` on 0.40.12): `Objects.hash(..)`, `Objects.equals`, `Objects.hashCode`, `Map.computeIfAbsent/
  computeIfPresent/compute/merge/replace`, `containsValue`, a `Hashtable`/`WeakHashMap`/`ConcurrentMap` key operation,
  `Vector`/`ArrayDeque` lookups, `Collections.frequency`, `Arrays.hashCode/equals` over objects, `Set.of`/`Map.of`/
  `Set.copyOf`, and a stream's `distinct()`, `toSet()`, `groupingBy`/`toMap` keys. The owner's kind is asked of the JDK
  class, not matched by name. Against 0.40.12's R1199 line over the 762-entry corpus: ADDED 576, REMOVED 0, CHANGED
  3,616; 83 rows gain a concrete effect (all 86 gaining rows traced to such a call or a callee that is one, by an
  independent javap check), 1,128 newly `Unknown` (0.031% of analysed units). Residual: `Map.entry(k, v).hashCode()`
  (R1204, open).
- ⚠ **A value known only as `Object` that the JDK hashes or compares is now DISCLOSED instead of silent** (R1201): an
  element from a factory declared `Object` put in a list then hashed, a key read through erasure handed to `put`/
  `contains`/`get`, `Objects.equals` over an `Object` field, and an `Object` argument to a helper that hashes it — each
  executed on JDK 21, each absent under `deny Fs Unknown` on 0.40.12. Such a site reports `Unknown` (`dispatch:java.lang.Object.hashCode|equals`) where some
  override in the scan carries an effect it does not already report. A container's static key type closes it
  (`Map<String, ..>`) or resolves it (`Map<Term, ..>` charges `Term.hashCode`: 49 rows). Over the 762-entry corpus:
  3,812 rows newly `Unknown` (0.11% of 3,588,929 analysed units), 0 lost. Still not attributed: a direct
  `o.equals(..)`/`o.hashCode()` on an `Object` past the twelve-override CHA bound (measured at 14,338 more rows with
  `CANDOR_R1201_FLOOR=all`; off by default; R1205, open).

## [0.40.12] — 2026-10-16

- **`jbang-catalog.json` points at the v0.40.12 jar.**
Two changes users will see. First, sorting and ordered containers: a comparator is now charged where a sort or a
`TreeSet`/`TreeMap`/`PriorityQueue` runs it, and the elements' `compareTo` is reached in many more shapes (a map's
values, a stream past `map`/`flatMap`, a container held in a field, a callee's inserts) — each a **silent
under-report** on executed code (R1184, R1188, R1189, R1195, R1198). Second, **the generated framework table now
discloses 31,667 framework members as `Unknown`** (R1193): where a framework's own scan reports `Unknown` beside
effects the table cannot vouch for (jackson's `ObjectMapper.treeToValue`, `readValue`, `writeValueAsString`; Spring's
`AnnotationMetadata.introspect`, `MergedAnnotations.from`, `CodeBlock.of`; JNA's `Pointer.getInt`), a project that
calls the member without scanning the framework used to read that call as effect-free and now reads `Unknown` with
reason `dep:<member>`. SOUNDNESS R1183, R1184, R1188, R1189, R1191, R1193, R1195 and R1198 close here; R1190 is
kept as it was (the charge stands).

- ⚠ **Gates that change verdict on real code.** Measured against the published 0.40.11 jar over the 762-entry JVM
  corpus (`bin/corpus-ab.py`, clean environment, JDK 21): ADDED 3,265 rows, REMOVED 0, CHANGED 13,326. Each gate is
  scoped to the method named. These now **fail where 0.40.11 passed**:
  - a scoped `deny <E>` over 159 rows that gain a concrete effect (139 of them previously carried none), each a
    comparator's `compare` or an element's `compareTo` the call now reaches: groovy 3/4's
    `DefaultGroovyMethods.toSorted`/`intersect` and their `dgm$` dispatchers (54 rows; `NumberAwareComparator.compare`
    runs Groovy's dynamic `compareTo`), JDA's `MemberImpl.getRoles`/`canInteract(RichCustomEmoji)`/`PermissionUtil`
    (`deny Clock`), liquibase's SQL generators and `UnparsedSql` constructors (`deny Db`, `Fs`, …), spring-core's
    `ReflectionHintsWriter.write` and `SpringFactoriesLoader.load` (`deny Fs`), couchbase-core-io's shaded netty
    `HttpPostRequestDecoder.getBodyHttpData` and `IpSubnetFilter.accept`, micronaut-core's `OrderUtil.sort`, geode's
    `SortedResultMapImpl`, orientdb's `OTransactionIndexChanges.getCeilingKey`/`getFloorKey`, jgit's
    `DescribeCommand.getBestMatch` (`deny Exec`), testng's `PreserveOrderMethodInterceptor.intercept` (`deny Log`),
    hibernate's `ParameterMetadataImpl.verifyOrdinalParamLabels` (`deny Db`), spring-integration's
    `findLastReleasedSequenceNumber` (`deny Clock`), dbunit's `SortedTable`, ant's `EchoProperties.sortProperties`;
  - `deny Unknown` over 4,912 rows that newly carry `Unknown` (3,013 of them carry nothing else). Most are R1193's
    framework disclosure (4,702 rows in the R1193 lane's own A/B): jna-platform (912 rows across its two jars), anthropic-java-core, adyen, keycloak-core,
    messagebird, web3j, postmark (`DataHandler.toJson`/`fromJson`), arangodb, redisson, twilio, consul-client, ktor,
    and Spring's own modules calling one another without the callee scanned (spring-beans
    `AutowiredAnnotationBeanPostProcessor.findAutowiredAnnotation`, spring-context, spring-data-*, spring-aop, the
    AOT `RuntimeHints` registrars). The rest are the ordering disclosures (a comparator from a dependency, a
    `Comparable` key of a chained dependency's class).

  **Nothing passes where 0.40.11 failed**: no row is removed, and no row loses a concrete effect or `Unknown`
  (corpus-ab buckets 3 and 3u are 0). Eight sampled gates were re-run on the published jar and on this release's
  clean build, in a clean environment: `deny Fs DefaultGroovyMethods.toSorted(Iterator)` (groovy 4.0.21), `deny Exec
  DescribeCommand.getBestMatch` (jgit 6.10), `deny Clock MemberImpl.getRoles` and `deny Clock
  MemberImpl.canInteract(RichCustomEmoji)` (JDA 5), `deny Log PreserveOrderMethodInterceptor.intercept` (testng
  7.10.2), `deny Unknown DataHandler.toJson` (postmark 1.10.2) and `deny Unknown
  AutowiredAnnotationBeanPostProcessor.findAutowiredAnnotation` (spring-beans 6.1.10) each pass on 0.40.11 and fail
  now; `deny Net Db Exec MemberImpl.canInteract` passes on both. A scope that names a method without its parameter
  list also covers its other overloads, several of which were charged in 0.40.11 already.

The **ordering residuals of R1195** are closed (R1198, **silent under-reports**, each executed on JDK 21 and absent
under `deny Fs Unknown` on main): a container in a field of an object held in a field (`o.add(x); o.sort()` through
`Outer.bag.items`, a getter's result, a `Bag` handed to a constructor), `equals`/`hashCode` a callee runs over the
container in a field of the object its caller handed it, a callee's inserts that are not a `new` (a factory's return, a
field, a cast), and `collect(toCollection(() -> new TreeSet<>(cmp)))` with a captured comparator. A twin is no longer
taken on an instance field's global cell: on main that merged every instance, so `b.bag.order()` was charged with
another `Outer`'s elements (an over-charge R1195 introduced; 0.40.11 never had it). A comparator parameter whose caller
is outside the scan was already disclosed.

The **ordering residuals** of R1179/R1184/R1188/R1189 are closed (R1195, **silent under-reports**, each executed on
JDK 21 and absent under `deny Fs Unknown` on 0.40.11): a stream with no collection behind it
(`Stream.iterate/generate/concat`, a builder, `StreamSupport`) and a `flatMap` stage now carry their elements to
`sorted()`; a natural-ordering comparator reached through a method's return or a field orders the container built with
it; and a container in a FIELD is followed per receiver, so `b.put(x); b.order();` charges `x`'s `compareTo` while a
second instance of the same class stays clean (the per-instance merge is what once smeared stanford-corenlp). A
callee's own `new` elements inserted into a container its caller handed it now reach the caller. A comparator from a
dependency (a return, a field) or a project field nothing in the scan stores is disclosed where a sorted container runs
it, as `l.sort(depCmp)` already was.

- ⚠ **Gates that change verdict on real code.** Against main over the 762-entry corpus: 4 rows gain a concrete effect
  (spring-core's `ReflectionHintsWriter.toAttributes`, whose `Stream.concat(..).sorted()` runs `ExecutableHint.compareTo`),
  and 83 rows (0.0030%) newly carry only `Unknown` — mostly a `TreeMap` built with kotlin's `CASE_INSENSITIVE_ORDER`
  (anthropic-java, okhttp), which `deny Unknown` now reports. No row loses an effect or a disclosure.

A framework member the generated framework table could not vouch for no longer reads as pure to a project that calls it
without scanning the framework (R1193, a **silent under-report**): where the framework's own scan reports `Unknown`
beside effects the table's closure does not reach (jackson's `ObjectMapper.treeToValue` reads `[Fs, Log, Unknown]`),
the call is now disclosed as `Unknown` (31,667 members). And a regeneration never drops a member's last line while
its body still carries `Unknown` (R1189's floor).

- ⚠ **Gates that change verdict on real code.** Measured over the 762-entry corpus: 4,702 rows (0.171%) newly carry
  `Unknown` — 2,845 of them only `Unknown` — so `deny Unknown` moves on them (sampled 8 of 8, and the whole-scan gate on
  postmark and sendgrid-java); no concrete effect moves.

A **comparator** is now charged where it runs, closing three **silent under-reports** on executed code. A
`TreeSet`/`TreeMap`/`PriorityQueue`/skip list built with `Comparator.comparing(f)` charges the KEY's `compareTo` on
insert and lookup (R1188; at a `sort`/`sorted`/`max` the same comparator was already disclosed as an opaque callback and
is now also resolved), and a comparator OBJECT's own `compare` — `new TreeSet<>(new RevCmp())`, a static `INSTANCE`, a
field, a factory's return, a comparator or container handed to a helper — is charged at the `add`/`put`/`addAll`/
`floorKey`/`sort` that runs it (R1189). A HashMap-backed key of a chained dependency's `Comparable` class is now
disclosed as `Unknown[dispatch:java.lang.Comparable.compareTo]` exactly as a project key already was (R1191).
`sorted().count()` stays charged: JDK 9+ skips that sort on a sized stream, but JDK 8 runs it (executed; R1190).

- ⚠ **Gates that change verdict on real code.** Against the published 0.40.11 jar over the 762-entry JVM corpus
  (`bin/corpus-ab.py`): ADDED 35, REMOVED 0, CHANGED 836; bucket 1 134, bucket 2 89, buckets 3/3u 0; 0 of 8,667,679
  call-graph edges dropped. Against this branch's base the comparator change alone is bucket 1 104, bucket 2 3, every
  one traced to ~20 comparator `compare` edges each read in bytecode — e.g. `deny Exec` over jgit's
  `DescribeCommand.getBestMatch`, `deny Clock` over spring-integration's `findLastReleasedSequenceNumber`, `deny Db`
  over hibernate's `ParameterMetadataImpl.verifyOrdinalParamLabels`, `deny Log` over testng's
  `PreserveOrderMethodInterceptor.intercept`, each 0 -> 1. The effect sets are those comparators' own `compare` bodies.

Sorting, or inserting into a naturally-ordered container, now reaches the elements' `compareTo` in seven shapes
0.40.11 read as absent, a **silent under-report** on executed code (R1184): a map's VALUES, an erased `T[]` array
(and `toArray()`), a stream past a `map` stage, `Collectors.toCollection(TreeSet::new)` and
`toMap/groupingBy(.., TreeMap::new, ..)`, a value a helper adds to the caller's list, a natural-ordering comparator
(`Comparator.naturalOrder()`/`reverseOrder()`, `Collections.reverseOrder()`, `Eff::compareTo`), and a dependency's
`SortedSet` return. Two shapes cannot be decided from bytecode and are now **disclosed** as
`Unknown[dispatch:java.lang.Comparable.compareTo]`, never charged: a dependency's `Set`/`Map`/`Collection` return (its
allocation is out of sight), and a HashMap-backed key of a type that is `Comparable` of itself (a bucket of 11+
colliding keys becomes a tree that runs `compareTo`). A `TreeSet`/`TreeMap` built in the same method with a lambda
comparator no longer charges its elements' `compareTo` (R1183, an over-charge); one built with a comparator OBJECT,
or reached through a field or parameter, keeps the charge, because its comparator may run `compareTo` itself
(unboundid's `ReverseComparator` does).

- ⚠ **Gates that change verdict on real code.** Measured against the published 0.40.11 jar over the 762-entry JVM
  corpus (`bin/corpus-ab.py`; ADDED 21, REMOVED 0, CHANGED 252; no concrete effect and no `Unknown` lost, 0 of
  8,667,679 call-graph edges dropped). 30 rows gain a concrete effect — e.g. `deny Clock` over JDA's
  `MemberImpl.getRoles` (`roles.sort(Comparator.reverseOrder())` runs `RoleImpl.compareTo`), `deny Log` over
  kafka-streams' `Tasks.tasks`, `deny Fs` over liquibase's SQL generators (`new UnparsedSql(.., objects...)` hashes
  them), ignite's `GridCacheTtlManager.removeTrackedEntry` and byte-buddy's `MethodGraph..Ambiguous.of`; each
  sampled gate re-run on both jars went 0 -> 1. 86 rows newly carry `Unknown` only (0.0031%), 15 of them the new
  disclosures (kafka-streams' `TaskId` keys, ignite's cluster nodes, geode, netty's `DefaultChannelGroup`).

## [0.40.11] — 2026-10-15

- **`jbang-catalog.json` points at the v0.40.11 jar.**
Sorting or ordering a collection of project values now charges the elements' `compareTo` — 0.40.10 read that call
absent unless the element was the call's own argument, a **silent under-report** on executed code (R1179). Handing a
collection of project values to a chained dependency is now disclosed as `Unknown` (R1174), and a scan that ran a
large Scala jar out of a 3 GB heap now finishes. SOUNDNESS R1174 and R1179 close here.

- ⚠ **Gates that change verdict on real code.** Measured against the published 0.40.10 jar over the 762-entry JVM
  corpus (`bin/corpus-ab.py`; ADDED 55, REMOVED 0, CHANGED 574). Each gate is scoped to the method named. These now
  **fail where 0.40.10 passed**:
  - `deny Log` over kafka-streams 3.7's task registries and assignors — `Tasks.addTask`, `addActiveTasks`,
    `removeTask`, `replaceActiveWithStandby`, `TaskManager.addTask`, `ClientState`'s constructors and
    `assignActiveTasks`, `TaskMovement`'s movement methods (32 rows: `TaskId.compareTo` logs, and these keep
    `TreeMap`/`TreeSet`s of task ids) — and over itext-kernel 8's `GenericNameTree.getKeys`. (Seven interface-union
    rows, `TasksRegistry`'s and `IPdfNameTreeAccess.getKeys`, carry the same new `Log`.)
  - `deny Fs` (and `Clock`) over lucene-core 9.11's `Query.visit` implementations (`TermQuery`, `PhraseQuery`,
    `MultiPhraseQuery`, `SynonymQuery`, `TermInSetQuery`, `AutomatonQuery`, …) and `QueryVisitor.termCollector`;
    0.40.10 returned exit 2 (incomplete) on the sampled `TermQuery.visit` gate, 0.40.11 returns exit 1.
  - `deny Fs`, `Log`, `Clock` and `Env` over unboundid-ldapsdk 7's `RDN.getNameValuePairs` and
    `InMemoryDirectoryServer.createSnapshot`; `deny Fs`, `Log`, `Net` and the rest over ignite-core 2.16's
    `ClientImpl.allVisibleNodes` and `GridCacheMvccManager.unfinishedLocks`, geode-core 1.15's
    `FreeListManager.freeHuge` and stanford-corenlp 4.5's `SemanticGraph.yield`.
  - `deny Unknown` over 48 rows, mostly jetty-http, unboundid-ldapsdk, bc-fips/bcprov, junit-platform-console,
    testcontainers, lucene-core, ignite-core, geode-core and commons-configuration2's `NodeUpdateData.<init>`.

  **Nothing passes where 0.40.10 failed**: no row is removed and no concrete effect or `Unknown` is lost. R1174's
  disclosure moves no gate on the real chained census (305 consumers). Five sampled gates were re-run on the
  published jar and on this release's build, in a clean environment: `deny Log` over kafka-streams'
  `Tasks.addTask` and itext's `GenericNameTree.getKeys` and `deny Fs` over unboundid's `RDN.getNameValuePairs` pass on
  0.40.10 and fail now; `deny Fs` over lucene's `TermQuery.visit` goes from exit 2 to exit 1; `deny Net Db` over
  `Tasks.addTask` passes on both.

- ⚠ **An ordering over an erased container now charges the elements' `compareTo` (SOUNDNESS R1179).**
  `Collections.sort(l)`, `l.sort(null)`, `Arrays.sort(a)`, `Collections.max/min/binarySearch`, `stream().sorted()`,
  and a natural-ordered `TreeSet`/`TreeMap`/`PriorityQueue`/skip list built from, filled with or handed an element
  run each element's `compareTo` (executed on JDK 21 for every member). 0.40.10 read all of them absent unless the
  element was the call's own argument. A declared `Set`/`Map` counts as sorted only where a natural-ordered
  allocation reaches it; a `Comparator`-built container runs the comparator instead. A method doing this to its
  own collection parameter charges its caller, over the caller's argument; a map's elements are its keys. This is
  a resolution: gates that change verdict are `deny <E> <fn>` over code that sorts or orders effectful types.
  Measured against the published 0.40.10 jar over the 762-entry JVM corpus (`bin/corpus-ab.py`): ADDED 55 rows,
  REMOVED 0, 59 rows gain a concrete effect, 27 gain `Unknown` only, no effect or `Unknown` lost, no call-graph
  edge dropped. Every new charge was traced to its call site and read: kafka-streams' `TaskId.compareTo`
  (which logs) through its `TreeMap`/`TreeSet` task registries, unboundid's `DN`/`RDN` sorted sets, ignite's
  discovery ring, stanford-corenlp's sorted dependency lists, picocli's `LinkedHashSet` copies.
- ⚠ **A collection or array of project values handed to a chained dependency is disclosed (SOUNDNESS R1174).** The
  dependency may store it and compare, hash or sort it later (executed); its report cannot say so. The call is now
  `Unknown` with reason `dispatch:<owner>.<member>` wherever an element type's override carries a concrete effect —
  the disclosure a project value handed over directly already got (R1166). Priced as a disclosure: with EVERY external
  owner treated as chained (an upper bound; the generated chained census passes `null` arguments, so it cannot
  reach this), 335 of 2,748,695 corpus rows newly carry `Unknown` (0.012%, 18 entries, 243 of them in
  stanford-corenlp), no concrete effect moves. On the real chained census: 305 consumers, no probe changed state.
- **ElementFlow's walk from a value to its containers is a visited-set union, computed once per value.** It walked
  every path through a body's locals to depth 12, which is exponential where one local has many stores; once chained
  calls made most of scala-compiler's bodies relevant, that ran a scan out of a 3 GB heap. Now 14.5 s / 1.37 GB.

## [0.40.10] — 2026-10-14

- **`jbang-catalog.json` points at the v0.40.10 jar.**
- ⚠ **Gates that change verdict on real code — in BOTH directions.** Measured against the published 0.40.9 jar over
  the 762-entry JVM corpus (`bin/corpus-ab.py`, clean environment, empty config, no dependencies chained; each jar
  version counts separately). Each gate is scoped to the method named; sampled gates were re-run on the published
  0.40.9 jar and on this release's jar and moved as stated.

  These now **pass where 0.40.9 failed**, because a list `add` no longer charges the element's `equals`/`hashCode`
  (R1166). That charge was false: `ArrayList.add` never calls either. 4,484 rows lose a concrete effect and 1,625
  lose `Unknown`; an independent audit with its own bytecode reader traced the removal set before this shipped.
  - `deny Fs` over ant's `Concat.add` and zookeeper's `MultiOperationRecord.add` (sampled), and over liquibase's
    `ChangeSet.addChange`.
  - `deny Log` over protobuf-java's `Api$Builder.addMethods(Method)` (sampled; the `Method$Builder` overloads
    still fail), google-cloud-spanner's `Struct$Builder.add` and kafka-clients' `ImplicitLinkedHashCollection.sort`.
  - `deny Llm` and `deny Net` over spring-ai-model's
    `DefaultToolCallingManager.buildConversationHistoryAfterToolExecution` (sampled for `Llm`).
  - `deny Unknown` over 1,625 rows, among them protobuf-java's generated `add*` builder methods.

  These now **fail where 0.40.9 passed**: 3,308 rows gain a concrete effect and 590 gain `Unknown` (216 of them
  units the report did not carry before). They come from a caller now charged the `equals`/`hashCode`/`toString`/
  `compareTo`/iterator override it hands to a generic method, and from the collection operations that really run
  an element's `equals`/`hashCode` (a collection's own `equals`/`hashCode`, `removeAll`/`retainAll`/`containsAll`,
  a hashed copy). Where the type cannot name one body, the call is disclosed `Unknown`.
  - `deny Net` over jedis's `Pipeline.close` (sampled), and `deny Fs`, `deny Net` and `deny Exec` over
    kafka-clients' `AbstractFetch.closeInternal` (sampled for `Fs`).
  - `deny Fs` over jetty-server 11's `HttpChannelState.complete`/`asyncError` and `AsyncContextState.complete`, and
    over liquibase's `ChangeSet.removeAllChanges` (`deny Net` too).
  - `deny Log` over guava's `AbstractTable.equals`/`hashCode` and `AbstractMultimap$EntrySet.hashCode`, including
    the copies shaded into curator-client, launchdarkly and couchbase-core-io.
  - The largest groups by row count are couchbase-core-io and assertj-db, which shade guava and byte-buddy; their
    rows move in both directions.

  Counts: ADDED 404, REMOVED 670, CHANGED 42,682 rows.
- ⚠ **The κ framework-hedge table is regenerated against this engine** (`ab85818`; 76,618 → 76,392 entries). It is
  derived from the engine's own scans, so R1166 moved it. 30 entries are added (spring-core's shaded javapoet, joda-time's
  interval `equals`, guava's `Predicate.equals`, one spring-core member), so a call into them now reads `Unknown`.
  256 are removed (240 twilio TwiML builder methods, 11 spring-data-mongodb aggregation/update builders, 3
  commons-lang3 `addContextValue` methods), so a call into them no longer does. Most are list-building methods
  (`addChild`, `addText`, `addContextValue`) whose only hedge was the false `List.add` charge above.
- **The 0.40.10 jar's build facts.** Built clean (`./gradlew clean shadowJar`) with `JAVA_HOME` set to JDK 21; its
  four `jdk-*.idx.gz` resources and both κ tables are byte-equal to the checked-in files, and
  `soundness/jdk_index/derive.sh --check` and `soundness/kappa_table/derive.sh --check` against this jar both pass
  in a clean `env -i`.
- **`jbang-catalog.json` pointed at the v0.40.9 jar** after that release (`9b5d7c2`).
- ⚠ **A generic method runs its caller's override, and the caller is now charged it (SOUNDNESS R1166).**
  `<T> boolean same(T a, T b) { return a.equals(b); }` erases to `Object.equals`, and `<T> int
  count(Iterable<T> it)` to `Iterable.iterator`. With the generic in a CHAINED library, a caller passing a
  type whose `equals`/`hashCode`/`toString`/`compareTo`/`Iterable.iterator`/`Iterator.next` wrote a file was
  ABSENT (executed, all six); in one tree past twelve overrides the four Object-protocol callers were ABSENT.
  In ONE TREE a method that dispatches such a member (the §4 Object protocol, or an interface member of a
  `java.*` κ owner) on its own PARAMETER is now a re-entry sink for that parameter: the caller is charged the
  override of the type it passes where that type names ONE body (a provable `new T`, or a project declared
  type all of whose runtime types resolve to one body), analysed for that receiver (a specialised copy, so a
  `this`-call inside it does not fan out over sibling subclasses). Where the type cannot name one body and
  admits an effectful override, the call is disclosed `Unknown` (`dispatch:<owner>.<member>`). ACROSS A CHAIN
  nothing new is published (no `dispatchesOn` key for a JDK-owned member): a call into a chained dependency
  passing a project type whose override of one of these members carries a concrete effect is disclosed
  `Unknown` with the same reason — the six executed chained callers now fail `deny Fs Unknown`.
- ⚠ **The equals/hashCode re-entry table now follows the JDK, and a collection runs its elements'
  contracts (R1166).** A list `add` no longer charges its argument's `equals`/`hashCode`, and a list lookup
  (`contains`/`indexOf`/`remove`) charges `equals` only; hashed and unknown sets/maps still charge both, and
  `Objects.equals(a, b)`/`Objects.hashCode(o)` are added. What the `add` charge used to stand in for is now
  modelled on its real path: a collection's `hashCode`/`equals`, `removeAll`/`retainAll`/`containsAll`, and a
  hashed collection built from it (`new HashSet<>(l)`, `addAll`) charge the `equals`/`hashCode` of the element
  types added to it — through a local, a field, a helper's return, a JDK wrapper and a declared element type.
  The parameterized-logging name rule no longer makes a PARAMETER contract for a project's own method or a
  non-logger owner; the call-site re-entry it already made is unchanged.
- **A method resolved on an exact type runs the JVM's body:** a JDK superclass's method is chosen before a
  project interface's default (`class C extends LinkedHashMap implements View` runs `LinkedHashMap.forEach`).
- **A `checkcast` keeps a null constant null** (`(T) null` is still null for the argument contract).

## [0.40.9] — 2026-10-13

- **`jbang-catalog.json` points at the v0.40.9 jar.**
- **The 0.40.9 jar's build facts.** Built clean (`./gradlew clean shadowJar`) with `JAVA_HOME` set to JDK 21; its
  four `jdk-*.idx.gz` resources are byte-equal to the checked-in files, and `soundness/jdk_index/derive.sh --check`
  and the κ table's `--check` against this jar both pass in a clean `env -i`.
- **Version-only cut to keep the family on one build line — no change to candor-java's analysis since
  0.40.8.** The engine source is identical to the v0.40.8 tag (`64bf9d4`); since then only
  `jbang-catalog.json` moved to the 0.40.8 jar. candor-rust carries scan-only fixes that close silent under-reports (operators reached through a cast,
  a reference-to-primitive impl or a macro-made impl; glob-imported types; a bin calling its own library;
  `macro_rules!` names defined twice; `pub` trait default bodies; R1150–R1157, R1159–R1162) and drops the
  `Rand` charge on `getrandom::Error`'s methods, and candor-spec carries the register only (`SPEC.md` and
  `conformance/` are unchanged since 0.40.8).


## [0.40.8] — 2026-10-13

- **`jbang-catalog.json` points at the v0.40.8 jar.**
- **The 0.40.8 jar's build facts.** Built clean (`./gradlew clean shadowJar`) with `JAVA_HOME` set to JDK 21; its
  four `jdk-*.idx.gz` resources are byte-equal to the checked-in files, and `soundness/jdk_index/derive.sh --check`
  and the κ table's `--check` against this jar both pass in a clean `env -i`.
- **Version-only cut to keep the family on one build line — no change to candor-java's analysis since
  0.40.7.** The engine source is identical to the v0.40.7 tag (`c1e0c8e`); since then only
  `jbang-catalog.json` moved to the 0.40.7 jar. candor-rust carries scan-only operator, comparison,
  macro-expansion and parameter-typing fixes (R1130, R1131, R1136, R1137, R1139–R1146, R1149), and candor-spec
  carries the register only (`SPEC.md` and `conformance/` are unchanged since 0.40.7).

## [0.40.7] — 2026-10-12

- **`jbang-catalog.json` points at the v0.40.7 jar.**
- **Version-only cut to keep the family on one build line — no change to candor-java's analysis since
  0.40.6.** The engine source is identical to the v0.40.6 tag (`0121f91`); since then only
  `jbang-catalog.json` moved to the 0.40.6 jar. candor-rust carries the scan-only drop-glue and comparison fixes
  (R198, R200/R1121, R201, R209, R323, R1111, R1120, R1122–R1125, R1127, R1129, R1134 and R1128's derive
  route), and candor-spec carries the register only (`SPEC.md` is unchanged since 0.40.6).
- **The 0.40.7 jar's build facts.** Built with `JAVA_HOME` set to JDK 21; its four `jdk-*.idx.gz` resources
  are byte-equal to the checked-in files, and `soundness/jdk_index/derive.sh --check` and the κ table's
  `--check` against this jar both pass in a clean `env -i`.
- **Test harness only, no engine change: `soundness/mutation_probe.sh` has teeth again.** (1) The
  `jackson_file` mutation disabled the two hand-written jackson rules in `Classifier.java` but not the
  GENERATED framework table (`framework-reach.tsv`, since R492/R727), which also charges
  `ObjectMapper`/`XmlMapper`/`YAMLMapper`/`CsvMapper` `readValue`/`readTree`/`writeValue` over File/Path/URL —
  so `kappa_libs_probe` stayed green and the weekly soundness run reported it MISSED. The mutation now also
  drops the table's `com/fasterxml/jackson/` rows on load (scoped to jackson; not the global
  `-Dcandor.frameworkReach=off`). (2) The harness read ANY non-zero probe exit as "mutation caught", so a
  probe that crashed — e.g. `kappa_libs_probe` on JDK 17, "fixture does not compile" — scored as caught. A
  verdict now needs the probe's own words (a named GAP/FAIL line for red, its OK line for green); anything
  else is `PROBE-ERROR` and fails the run. Every probe must also be a real green on the UNMUTATED engine
  before any mutation is scored (exit 2 otherwise). Logs move from fixed `/tmp/mut_*.log` to a per-run dir.


## [0.40.6] — 2026-10-11

- **`jbang-catalog.json` points at the v0.40.6 jar.**
- **Version-only cut to keep the family on one build line — no change to candor-java's analysis since 0.40.5.**
  The engine source is identical to the v0.40.5 tag (`85cf5a5`); since then only `jbang-catalog.json` moved to
  the 0.40.5 jar. candor-rust carries R1098 and the drop-glue per-row fixes, candor-swift R1109, and
  candor-spec a SPEC §3.1/§6.2 clarification (a class filter is answered as written; a present-and-empty
  `netClass` is read as absent) that codifies how every engine, this one included, already answered.
- **The 0.40.6 jar's build facts.** Built with `JAVA_HOME` set to JDK 21; its four `jdk-*.idx.gz` resources are
  byte-equal to the checked-in files, and `soundness/jdk_index/derive.sh --check` and the κ table's `--check` against
  this jar both pass in a clean `env -i`.


## [0.40.5] — 2026-10-11

- **`jbang-catalog.json` points at the v0.40.5 jar.**
- ⚠ **A call into a surveyed framework member whose override ships in ANOTHER surveyed jar now discloses, or is
  resolved when that jar is chained (SOUNDNESS R1097).** R1096's override union reads only the declaring jar, so
  ktor-http's `OutgoingContent.getContentLength()`, handed ktor-server-core's `LocalFileContent`, stats the file
  (executed: 12345, then 7 after a rewrite, 0 after a delete) while the caller read ABSENT — `deny Fs` and
  `deny Fs Unknown` both exit 0. The table now records each public, non-final instance member that another
  surveyed jar overrides with a body that does more than its row (169 members, `O` lines in
  `framework-hedge.tsv`). At a dispatched call on that owner the engine joins the override's row from a chained
  report (`CANDOR_DEPS`) when one names the overriding class, and otherwise adds `Unknown`
  (`dispatch:<owner>.<member>`). A `super.m()` call and a provably exact receiver of another type are left alone.
  The spring-messaging `receive()` that already disclosed was never this mechanism: it is the Spring `*Template`
  name floor. Corpus A/B against published v0.40.4 (762 jars): ADDED 942, REMOVED 0, CHANGED 1,726, no concrete
  effect, edge or `invisible` lost. 1,145 rows newly carry `Unknown` (0.042%), 996 of them through jackson's
  `JsonProcessingException.getMessage`, whose jackson-databind overrides this engine reads only as `Unknown`
  (twilio, 923 of the 942 added rows).
- **The 0.40.5 jar's build facts.** Built with `JAVA_HOME` set to JDK 21; its four `jdk-*.idx.gz` resources are
  byte-equal to the checked-in files, and `soundness/jdk_index/derive.sh --check` and the κ table's `--check` against
  this jar both pass in a clean `env -i`.

## [0.40.4] — 2026-10-10

- **`jbang-catalog.json` points at the v0.40.4 jar.**
- ⚠ **A call into a surveyed framework member now carries the effects of that framework's own overrides (SOUNDNESS
  R1096).** The κ table charged the body the static owner resolves to, so `AbstractSqlPagingQueryProvider.init(ds)`
  read pure while the `DerbyPagingQueryProvider` it was handed opened a connection. The table now applies the engine's
  bounded CHA at every consumer-facing instance member over the same jar: up to 12 overrides are unioned into the row
  (808 members gain an effect, 453 a non-cross-cutting one, none loses one), a broader fan-out that can add an effect
  is disclosed as `Unknown` (30 members), and a member whose own body was Unknown-only keeps that disclosure.
- ⚠ **`invokeAll`/`invokeAny` and `ForkJoinTask.adapt` are task hand-offs (SOUNDNESS R1093).** An opaque collection of
  tasks handed to an executor, or an opaque task wrapped by `ForkJoinTask.adapt`/`adaptInterruptible`, read pure while
  `submit(task)` disclosed; each now discloses `task-handoff:` `Unknown`. A provably-null collection does not.
- ⚠ **JDK 25 callback invokers with an opaque argument now disclose (SOUNDNESS R1092).** `ScopedValue.where(..).call(op)`
  and `StableValue.orElseSet(supplier)` ran the argument while reading pure. The pinned JDK indexes (R1094) carry their
  facts, and an opaque argument to a JDK method the index proves invokes it is now gated by the JDK's own
  `@FunctionalInterface` (a new `jdk-functional.idx.gz`) as well as the hand list, so `ScopedValue.CallableOp`,
  `TemporalQuery` and `TemporalAdjuster` callbacks disclose `callback:` `Unknown` while `Iterable` (R183) still does not.
- ⚠ **The engine's derived JDK indexes no longer depend on the JDK that ran the build (SOUNDNESS R1094).** The SAM
  index, the invoking-HOF index and the native-image supertype index were generated from the Gradle daemon's own JDK;
  the published v0.40.3 jar carried a Corretto 17 derivation, so JDK 18+ functional interfaces and invoking HOFs read
  as plain calls. They are now checked-in files written by `soundness/jdk_index/derive.sh` from pinned Temurin
  17/21/25 images (Linux, macOS, Windows, unioned), hashed in `manifest.txt` and checked on every push; a build on
  JDK 17 and one on JDK 21 now produce identical jars. More opaque callbacks are disclosed as `Unknown`: against the
  published v0.40.3 jar over 762 corpus jars, 23 rows in 10 jars gain `callback:` `Unknown` (ADDED 7, CHANGED 16,
  REMOVED 0, no effect lost) — disclosures v0.40.3 users were missing because of the JDK that built it. The 0.40.4
  jar was built with `JAVA_HOME` set to JDK 21, and its four `jdk-*.idx.gz` resources are byte-equal to the
  checked-in files (`derive.sh --check` and the κ table's `--check` against this jar both pass in a clean `env -i`).

- ⚠ **A covariant/erased bridge no longer charges its real member with every subclass override (SOUNDNESS R1078).**
  The bridge shares the real member's report row, and its one call — `this.<real>()` — fanned out over CHA, so
  `Base.m` carried `Sub.m`'s effects and `super.m()` in a sibling did too (executed: both pure, `deny Fs` was 1). The
  bridge now edges only the overrides that are reached through it (a subtype without its own bridge descriptor);
  polymorphic call sites still fan out at the caller. The call's CHARGE is unchanged on purpose (a name rule on a
  member not proven pure stays its answer, R1052). The framework hedge loses 14 `U` lines (jdom2 `clone()`), whose
  `Unknown` was inherited through that fan-out.

## [0.40.3] — 2026-10-09

- **`jbang-catalog.json` points at the v0.40.3 jar.**
- ⚠ **The framework table's JDK package list is now a checked-in input, so the table no longer depends on the
  machine that generated it.** `framework-hedge.tsv`'s `J` lines came from the module list of whatever JDK ran
  `derive.sh`, and the scans read the caller's `CANDOR_*` environment. The committed table had been made under a
  JDK 17 `JAVA_HOME`, so weekly CI (Temurin 21, Linux) could not reproduce it. Now `soundness/kappa_table/jdk-packages.txt`
  is the union of the JDK 21 images for Linux, macOS and Windows (the release SOUNDNESS R814's census covered), and
  `derive.sh` clears `CANDOR_*` and the JVM option variables. `--check` passes under JDK 17 and JDK 21, on macOS and Linux.
  What changes in verdicts (rows in `framework-reach.tsv`: none):
  - `java.lang.foreign` (JDK 21 FFM) is the JDK's again. Its pure members (`Arena`, `MemorySegment`, layouts) had
    picked up a `dep:` `Unknown` for an "unsurveyed framework", so `deny Unknown` failed on pure off-heap code. The
    native boundary keeps its own reasons (`native:SymbolLookup.find`, `reflect:MethodHandle.invokeExact`,
    `libraryLookup` → `Exec`).
  - `jdk.incubator.foreign` and `com.sun.jarsigner` exist only in JDK 17, so they are now disclosed (`Unknown`)
    instead of granted. **Published v0.40.2 shipped this silence (SOUNDNESS R1082):** its table was built on JDK 17
    and granted `jdk.incubator.foreign` as JDK, so `CLinker.systemLookup().lookup(..)`, which resolves a native
    symbol, read as pure. Fixed here.
  - `CaffeineCache.get(Object, Callable)` (`U`) and `AbstractValueAdaptingCache.get(Object, Callable)` (`A`) are
    hedged again, as they were in v0.40.2. The scan reads caffeine's `Cache.get` as an unresolved dispatch, and the
    previous regeneration had lost both hedges.

- ⚠ **A class-path read through a loader that is not provably the program's own now discloses `Unknown`
  (SOUNDNESS R1077).** `loader.getResourceAsStream`/`getResource`/`getResources`, `someClass.getResourceAsStream`,
  `ResourceBundle.getBundle(.., loader)` and `ServiceLoader.load(type)` (the thread context loader) were `Fs` only.
  Through a remote `URLClassLoader` each was EXECUTED sending `HEAD`/`GET` to its server while `deny Net` exited 0.
  A loader from a parameter, a field, `Thread.getContextClassLoader()` or `new URLClassLoader` now adds `Unknown`
  (`dispatch:`); the program's own loaders (a class literal, `this.getClass()`, their `getClassLoader()`, the
  system loader, and `getBundle`/`load` with no loader argument except `ServiceLoader.load(Class)`) stay `Fs` only.
  Disclosed rather than charged `Net`, measured both ways over 762 jars against the R1052 build: `Unknown` on 4,846
  rows that had none (0.18%), nothing removed, only `deny Unknown` moves; charging `Net` instead would have put
  `Net` on 43,178 rows (1.57%) and flipped 38,000 `deny Net` gates, nearly all on local class-path reads.
  **The cost of disclosing: a bare `deny Net` still passes these reads** (exit 0). To fail on them, gate with
  `deny Net Unknown` or `deny Unknown`.

- ⚠ **Three leaf rules no longer over-charge, and the generated framework table stops carrying them
  (SOUNDNESS R1052).** Verdicts can only get GREENER, never on code that performs the effect:
  - `URL.openStream()`/`openConnection()`/`getContent()` and the URLConnection reads were `Net` whatever the
    scheme. A URL provably taken from the program's OWN class loaders — `X.class.getResource`,
    `getClass().getResource`, `X.class.getClassLoader().getResource(s)`, `ClassLoader.getSystemResource(s)`,
    an element of their `getResources` — is now read as `Fs`, exactly what `getResourceAsStream` (which the JDK
    implements as `getResource(n).openStream()`) is charged. A URL from a parameter, a field, a branch merge,
    `new URL(base, spec)`, `Thread.getContextClassLoader()` or any loader the method did not take from a class
    keeps `Net`: a remote `URLClassLoader`'s `getResource(..).openStream()` was executed sending `HEAD`+`GET`.
  - An owner-blanket rule (e.g. RestTemplate's whole-owner `Net`) and Spring AI's model-SDK blanket (`Llm`+`Net`
    on any call) no longer fire on a member whose surveyed body is PROVEN pure — a `P` line in
    `framework-hedge.tsv`, derived from the bytecode by `soundness/kappa_table/derive.sh` (2,140 members:
    `Prompt.getOptions()`, `RestTemplate.getMessageConverters()`, Spring AI options builders, …). Not "any
    helper inside the owner": that rule lost `KafkaTemplate.receive`'s real `Net` and was not shipped. A pure
    factory whose product does the I/O later (`MongoTemplate.query(X.class)` → `.all()`) keeps its rule, and a
    library body whose closure reaches a dispatch the table cannot follow keeps the rule's charge in the table.
  - `new RestTemplate(...)` is no longer `Net` by itself (javap: its constructors only allocate). The table
    still charges `new RestTemplate()`/`(ClientHttpRequestFactory)` `Net` — their closure reaches a dispatch the
    table cannot follow, so the over-charge is kept rather than guessed away.
  Corpus A/B vs published v0.40.2 (`bin/corpus-ab.py`, 762 jars): ADDED 0, REMOVED 629, CHANGED 4,079; no
  `Unknown`, `invisible` or concrete effect is added anywhere, and no `Unknown`/`invisible` is lost. 3,173 rows
  lose a concrete effect: 2,494 are `Net` -> `Fs` class-path reads (Fs kept), 679 are proven-pure members (Llm
  523 in Spring AI, Db 58, Clock 6, Net). An arm with the three switches turned off reproduces v0.40.2 exactly
  (0/0/0 over the same 762 jars). Framework table 51,766 -> 51,358 rows.

## [0.40.2] — 2026-10-09

- **`jbang-catalog.json` points at the v0.40.2 jar.**
- ⚠ **A GENERATED framework member -> effect table now charges what κ-covered framework members really do
  (SOUNDNESS R492/R727).** The covered-prefix grant certified every unmodelled member of ~51 namespaces pure, so
  e.g. groovy `ResourceGroovyMethods.deleteDir`, commons-csv `CSVParser.parse(File,…)`, Spring
  `FileSystemResource.contentLength`, JNA `Native.loadLibrary` and struts `DownloadAction.FileStreamInfo
  .getInputStream` left their callers absent and `deny Fs`/`deny Exec` exiting 0. `src/main/resources/candor/
  framework-reach.tsv` (51,766 members) is derived by `soundness/kappa_table/derive.sh` from this engine's own
  scan of 117 pinned framework jars (Maven Central coordinates + SHA-256 in `sources.tsv`): each consumer-callable
  member is closed over statically-resolved edges to the bodies whose `direct` effects the scan reported. It only
  ADDS side charges (an unnamed locator marks the surface incomplete); a member without a row is treated exactly as
  before. Charges present in only one surveyed version are not made; the logging frameworks and `<clinit>`s a
  library touches internally are not followed (see the generator). Every push checks the table's content and
  generator checksums (`KappaFrameworkReachTest`); the weekly workflow regenerates it byte-for-byte
  (`derive.sh --check`). **What it costs** (823 jars vs v0.40.1; detail in `soundness/kappa_table/README.md`):
  55,229 rows newly carry a concrete effect, 51.8% of them cross-cutting only (Clock/Log/Rand), concentrated
  in hubs — geode-core 16,224 rows from 5 `Native.register` sites, `new ObjectMapper()` → Clock, jna-platform
  `Structure.<init>` → Log, groovy `castToType` (narrowed to its ladder arm for a constant `String`/`Object`/…
  class: −812 of rest-assured's 1,802). A correct scoped `allow Fs in f /path` can go red: the side charge
  names no locator and marks the surface `incomplete` — 21 strict rows (bcjmail, spring-beans), 1,883 Fs /
  132 Net loose.
- ⚠ **The residue the table cannot vouch for now discloses `Unknown` (SOUNDNESS R492).** A call into a
  covered FRAMEWORK owner (not the JDK, kotlin/scala/groovy or the logging frameworks) with no classifier
  verdict and no table row discloses `Unknown` when the member has no surveyed body and a surveyed
  implementer is charged/unreadable or none exists (`dispatch:`), when the scan could read its body only as
  `Unknown` (`dep:`), or when its class is in no surveyed jar (`dep:`; e.g. `org.hibernate.criterion`).
  Members the table examined and found pure stay silent. 31,520 units (0.79%) newly carry `Unknown`.
- **The Spring `*Template`/`*Operations` `Unknown` floor no longer depends on grant membership (SOUNDNESS
  R1051).** Dropping `org.springframework` from the grant traded 475 of those `Unknown`s for a non-arming
  `invisible`; it is now independent (inert with the grant as shipped).
- **Exposed `SchemaUtils.createStatements` reads `Db` (SOUNDNESS R1050).** It was on the hand-written pure
  denylist, but calls `QueriesKt.exists` -> `DatabaseDialect.tableExists`, a metadata round trip — executed against
  H2 (`getMetaData`/`getTables`/`executeQuery` inside the call). Charged by the generated table.

## [0.40.1] — 2026-10-08

- **`jbang-catalog.json` points at the v0.40.1 jar.**
- **A scoped `allow` whose scope binds no function is now disclosed as a zero-match (SOUNDNESS R952).**
  SPEC §4 ⟨0.27⟩ covers any rule whose scope matches nothing, but the counting pass enrolled
  `deny`/`forbid`/`only` only: `allow Net in zzz.nomatch h` exited 0 in silence. It now prints the same
  `matched NO function` line and rides the verdict's `zeroMatch`; exit codes are unchanged, a scopeless
  `allow` stays exempt, and `gate --report` still refuses every `allow` (exit 2, no `zeroMatch`).
  Conformance PART 36 (c5)-(c7).

## [0.40.0] — 2026-10-07

- ⚠ **Declares spec 0.40** (was 0.39) — the family floor bump. This engine implements both ⟨0.40⟩
  halves that bind it: the AS-EFF-005 baseline guard no longer exempts a function absent from the
  baseline (SOUNDNESS R932; a new function performing a real effect now fails the gate, exit 1, with
  `origin:"new"`), and bind/listen for `Net` (SOUNDNESS R817/R949; a bind over an already-resolved address
  no longer enters `hosts` or hedges). The type-surface half is declared NOT APPLICABLE to the JVM (§2).
  **A gate that passed on 0.39.x can exit 1 on identical bytes** — see candor-spec SPEC §8 ⟨0.40⟩.

### ⚠ SOUNDNESS R965 FIXED (disclosed): R601's protected half

**What went wrong.** R601's `Unknown[callback:]` hedge was limited to PUBLIC fields. A dependency's
`protected Runnable task = () -> {}` dispatched by its own `fire()`, reassigned by a chained consumer's
subclass in another package, left the consumer's callers ABSENT: `deny Unknown` and `deny Fs Unknown
app.C.run` exited 0 over a file the program wrote (executed, two callers).

**The fix.** `Cha#foreignReassignableField` also accepts a PROTECTED field of a non-final class. The edges are
untouched, so the in-scan binding still charges its default's effects. Bare `deny Fs app.C.run` stays 0: naming
the consumer's lambda needs a field-keyed join, which is new wire (filed as a designed rung, not built).
Conformance PART 87's `java-pure-inherited` control was amended in candor-spec to accept a `callback:` hedge
beside a still-resolved edge. The other three engines already hedge this shape.

**Measured** (PRE = `2d428c9`, POST = this):
- `fx/r965`: `deny Unknown`, `deny Fs Unknown app.C.run`, `deny Fs Unknown app.C.runSub` 0 -> 1; bare
  `deny Fs` on both stays 0.
- `bin/corpus-ab.py`: 372 jars, 452 jars, and 15 chained pairs all ADDED 0 / REMOVED 0 / CHANGED 0, with no
  field values lost. The hedge fired at the same 68 public sites as before. None of the 66 protected κ-SAM
  fields in the 372 jars is write-set-bound: 51 bound fields in those same jars, 0 protected.
- `ChainedDispatchUnionTest`: R601's "protected stays unhedged" assertion is inverted, not deleted, and a
  new R965 test pins the consumer route plus a final-class control. Both fail before the change.

### SOUNDNESS R949 (java half): a literal name that is resolved is published in `hosts`

SPEC §2 ⟨0.40⟩, PART 96 arm `g_litdiscard`. A resolution's locator is the NAME. Before this change,
`InetAddress.getByName("evil.example")` marked `Net` incomplete but never named the host. The per-call
literal window reads through `netHostLiteral`, which rejects a bare dotted name by design. So `hosts`
never said what was reached, and an allowlist that named it could not certify it.

**The fix.** `getByName`/`getAllByName` capture their operand as a host when it is ONE literal on every
path and has the shape of a DNS name or IPv4 address. Two literals on a merge, a template, a concat, a
dotless name, a field-held name and a computed name all keep the mark, which is R949's other half.

**Measured.**
- `g_litdiscard`: `hosts` gains `evil.example`; `allow Net ok.example` stays 1; `allow Net ok.example
  evil.example` goes 1 → 0. `e_rtname` and `f_rtresolve` stay 1.
- `bin/corpus-ab.py` over 372 jars, PRE = the R817 change: ADDED 0, REMOVED 0, `inferred` 0. 20,371
  rows gained a host, from 2 captures (geode, 20,184 rows; hazelcast, 187 rows).
- Every added value is the one name captured in its entry. No row that was complete before gained a
  host, so no `allow` gate can go 0 → 1. One row lost `incomplete`: the capture site itself,
  `DistributionConfig._getDefaultMcastAddress`, whose only `Net` is `getByName("239.192.81.1")`
  through a local.

### ⚠ SOUNDNESS R817 (java half): a bind address is not a destination, a bind marks nothing, an accept marks

SPEC §2 ⟨0.40⟩, pinned by PART 96. Before this change the engine got bind and listen wrong in both
directions:
- `new DatagramSocket(new InetSocketAddress("10.0.0.5", 9))` published `hosts: ['10.0.0.5','10.0.0.5:9']`.
  That is the process's own address, reported as a destination it never reaches.
- Every JDK bind (`new DatagramSocket(0)`, `new ServerSocket(8080)`, `ds.bind(a)`, `ch.bind(a)`) marked
  `Net` incomplete. So a UDP client sending to one literal could never be certified.
- `s.send(new DatagramPacket(b, 1, InetAddress.getByName("10.9.9.9"), 53))` marked incomplete even though
  `10.9.9.9` was captured, at the `getByName` call.

**The fix.**
- A JDK bind no longer marks.
- A literal address that reaches only a bind is neither captured nor marked.
- A datagram send marks nothing when its packet is provably built here from a captured address and
  nothing can re-aim it (no `receive`, `setAddress`, helper call, field, return or merge).
- An ACCEPT on `ServerSocket`, `ServerSocketChannel` or `AsynchronousServerSocketChannel` (or a subtype)
  now marks `Net` explicitly. Before, an accept marked only when the server socket was not allocated in
  the same method; `new ServerSocket(8080).accept()` was covered by the bind hedge this change removes.

**Not changed: a runtime host NAME that is resolved still marks.** `new InetSocketAddress(h, 0)` and
`getByName(h)` send `h` to the resolver, whatever the address is used for. So PART 96's `b_rtbind` body
still exits 1 on this engine, through the resolution and not the bind. The same bind over a
`SocketAddress` parameter now certifies.

**Measured.**
- PART 96's java arms: `a_litbind` publishes no host and fails closed on the empty surface;
  `d_ephemeral` 1 → 0; `c_accept` stays 1.
- Executed: a peer the source never names received the accepted socket's byte, and `allow Net
  127.0.0.1` exits 1. The UDP client's datagram reached `127.0.0.1:18082`, and `allow Net 127.0.0.1`
  went 1 → 0.
- `bin/corpus-ab.py` over 372 jars (1,671,831 rows): ADDED 0, REMOVED 0, CHANGED 123, `inferred` changed
  on 0 rows, no `hosts` value removed.
- All 123 changes are a lost `Net` `incomplete`, each traced to a bind exemption: 85 in the unit itself,
  18 through a callee, 20 through an interface union. A seeded C3 is found by the same partition. Every
  one of the 123 has empty `hosts`, so `allow Net <host>` still fails closed on it: 0 gate flips.
- The first cut of this change was a cardinal sin. It treated a value with NO uses as "used only by
  binds", so a discarded `getByName("evil.example")` beside a benign literal certified (1 → 0).
  Reading the A/B's `bind-address` firings found it (hazelcast's `defaultKubernetesMasterReachable`).
  It is fixed, and pinned in `BindListenSurfaceTest`.

### ⚠ SOUNDNESS R682 FIXED: `scan --policy` gates the report entries `gate --report` gates

**What went wrong.** When the writer merged an interface union into a real bodiless entry, the two
routes stopped agreeing. Such an entry is an abstract member kept because its class declares a capability.
The written report then carried the union's effects, while `scan --policy` gated the classifier's map,
where that member is empty.

On `abstract class A { protected Eff e; abstract void m(); }` with one effectful subclass:
- `pure p.A` and `deny Fs p.A.m` exited 0 on the scan route.
- The same policies exited 1 on `gate --report`, over the report the same scan wrote.

The verdict documents differed on 190 of 372 jars and 152 of 452. That is 3,460 and 2,985 functions
judged by the gate route only, and never one judged by the scan route only.

**The fix.** `ReportWriter.buildEntries` builds the report's entries once. The scan route serialises
them and gates them. `Policy.withReportEntries` adds each real entry's own fields to the scan route's gate
input. That is a no-op for an entry nothing widened, and it never recomputes the merge.

**Measured.**
- Reports: byte-identical, with ADDED/REMOVED/CHANGED 0/0/0 on both 372 and 452.
- Route equality, the `--gate-json` documents from both routes compared byte for byte:
  - 372 jars: 190 differing → 1. The 1 is a target with no class files, which the scan refuses.
  - 452 jars: 152 differing → 0.
- Every newly judged function in a sampled 110 of 110 is a bodiless abstract entry.

### ⚠ SOUNDNESS R917 residual FIXED: a zero-implementer member with a real bodiless entry discloses

**What went wrong.** R917's `Unknown` was not merged into a hash claimed by a real bodiless entry, because
that merge used to reach only the report route. Those entries published `inferred: []`. A chained
consumer's join hit that empty set, so `goClaimed(AbsC h){ h.handle(); }` read ABSENT. `deny Unknown`
exited 0 over a plugin subclass that wrote a file (executed).

**The fix and its effect.** Since the R682 fix, the merge is seen by both routes, so the `Unknown` is now
merged. The executed fixture goes from 0 to 1 on `deny Unknown` and `deny Fs Unknown`. The producer's own
routes stay byte-equal.

**Cost.** Changed rows (372 / 452): 241 / 79 rows change, every one the abstract entry itself gaining its
own `dispatch:`.
- REMOVED 0, and 0 values lost.
- Flips across 76 jars and 1,144,801 analysed units: 296 at function scope (0.026%), 5 at class scope,
  0 at package scope, 0 at jar scope.
- Chained pairs: 4 rows change, all the consumer jars' own abstract entries.

### ⚠ SOUNDNESS R917 FIXED: a dispatch on a chained abstract class that nothing implements discloses `Unknown`

**What went wrong.** `goAbs(AbsH h){ return h.handle(); }`, where `AbsH` is a chained dependency's public
abstract class with no subclass anywhere, read ABSENT with no `dispatchesOn`. `deny Unknown` and
`deny Fs Unknown` exited 0 while a plugin subclass loaded at run time wrote a file (executed). The one-tree
scan reads `Unknown[dispatch:iface.AbsH.handle]`. This is R533's abstract-class twin: R533 discloses on an
INVOKEINTERFACE miss, but an abstract class's member is called by INVOKEVIRTUAL, the opcode of every
concrete method, so a miss there was an ordinary purity claim.

**Three parts.**
- **Producer: adds rows only.** A public abstract class's public or protected abstract member with no
  implementer publishes an `interfaceUnion` entry carrying `Unknown[dispatch:]`. That is what the producer
  reports in-scan for the same dispatch. A sealed class, a package-private class, and a hash already
  claimed by a real entry are left out.
- **Consumer: drops that hedge where its own subclasses answer.** The dependency's hierarchy sidecar must
  show the owner with no subtype. This mirrors R533's conjunct 4. Without the sidecar the hedge is kept.
- **Obligation 1's foreign arm now covers INVOKEVIRTUAL.** It needs evidence that the key names a
  dependency abstraction: a pure-only union, or a union the owning package published. Before this, a
  middle package dispatching on an abstract class with one pure implementer named nothing. A third
  package's effectful subclass then left the app's caller ABSENT (executed, `deny Fs` 0 → 1).

**Not closed (residual).** A zero-implementer abstract member whose hash is already claimed by a real
bodiless entry is still a hit with `[]`. This happens when its class `declares` a capability, or it is
an entry point. Merging `Unknown` into that entry would put it on the report route only, which is R682's
mechanism. Count: 308 such members over 372 jars, 98 over 452.

### ⚠ SOUNDNESS R601 FIXED: a reassignable field whose member cannot be named discloses `Unknown`

**What went wrong.** `public static Consumer<String> hook = s -> {}; fire(x){ hook.accept(x); }`
published no row for `fire`. R595 names the member for a reassignable field, but not for a κ-covered owner,
and the κ exclusion is right. A consumer that reassigned `hook` to an `Fs` lambda read its caller ABSENT:
`deny Unknown` and `deny Fs Unknown` exited 0 over a written file (executed).

**The fix.** Where R595's reassignability test fires and the member cannot be named, the site adds
`Unknown[callback:]` (`dispatch:` for a non-functional owner). The binding's edges are kept. The rule is
limited to public fields. A protected field is left unhedged on purpose: PART 87 pins an inherited
protected binding as a control that must stay unhedged, so the consumer-subclass reassignment path is a
recorded residual. The precise answer, a
field-keyed join, is new wire and is not built here.

**Measured** (PRE = `6c000a4`, POST = this; the same engine produces and consumes in each arm; reach comes
from `CANDOR_R533_DEBUG` and `CANDOR_R595_DEBUG`):
- **Standalone corpora.**
  - 372 jars: ADDED 1,912, REMOVED 0, CHANGED 85, 0 values lost.
    - 1,911 of the added rows are R917 union rows, which no gate addresses at their own qual.
    - R601's 68 sites (public only, after narrowing) put `Unknown` on 29 functions that lacked it:
      23 in couchbase-core-io, out of 143,939 analysed; 6 in spring-data-neo4j, out of 2,626.
    - That costs 0 package flips, 0 jar flips and 7 class-scope flips. The couchbase sites are its
      transaction test hooks, which are public instance fields.
  - 452 jars: ADDED 1,887 (all R917 union rows), REMOVED 0, and no `inferred` changes. After narrowing,
    R601 reaches 0.
- **15 real chained pairs** (63,455 analysed consumer units): REMOVED 0, 0 values lost.
  - 7 functions newly `Unknown`, all in s3: a function-scope over-hedge. sdk-core publishes
    `SdkRequest.overrideConfiguration` as zero-implementer, while aws-core's implementer arrives only as a
    pure-only union.
  - 25 added union rows.
  - About 560 rows gained `dispatchesOn` only, which is wire bytes.
- **PART 92 and PART 94, java-only arms:** all OK on both arms.

### ⚠ ⟨0.40⟩ The baseline guard compares a function ABSENT from the baseline against ∅ (SOUNDNESS R932)

`CANDOR_BASELINE` used to skip every function absent from the baseline as "new code, reviewed normally" —
so a whole new effectful package merged under a green gate. Now `prior(fn) = baseline[fn] ?? ∅`: a new
function that performs a real effect is **AS-EFF-005, exit 1**, and its message says it is *absent from the
baseline* (a key can also be "absent" because an added overload or a renumbered lambda renamed it) and leads
with `candor diff <this run's report> <baseline>`, then re-recording. A new pure function passes; a new
`Unknown`-only one is advisory but now **named** in a separate note (under `unknown-ratchet` it fails, prior
∅). Every AS-EFF-005 `--gate-json` row carries `origin`: `existing` / `new` / `unknown` (the ⟨0.12⟩ rule);
the callgraph sidecar now decides only that label — without it a formerly-pure function turning effectful
fires as `unknown` instead of slipping through. A missing baseline FILE, a corrupt sidecar and a
different-build baseline keep their postures (note / exit 2 / exit 2), so the upgrade flips nothing on day
one. Pinned by `NewFunctionBaselineTest` (PART 15d n1–n4 + 15b `absent`).


### Report and query JSON write `<` and `>` as themselves (`<init>`, not `\u003cinit\u003e`)

Gson's default HTML-safe escaping wrote every `<init>` / `<clinit>` in a report, its `.callgraph.json`
sidecar and `--json` query output as `\u003cinit\u003e`, which made committed baselines read as if they
held Unicode (a field report: 636 of each in one baseline). Both serializers now disable it. **The
parsed JSON is identical, so no gate, guard or ratchet verdict changes** — but the BYTES do: a baseline
regenerated with this build differs line-for-line from one written before it. Regenerate once, in its own
PR. Pinned by `JsonHtmlEscapingTest`.

### ⚠ SOUNDNESS R925 FIXED: every effect a call adds BESIDE its classified one is judged by the masking guards

**What went wrong.** Four call-site rules add an effect next to the classifier's single answer:
- the S3 transfer `Fs`;
- the AWS default credential chain's `Fs`/`Net`/`Exec`;
- jgit's `Exec` (it forks `git`) and its repository `Fs`;
- R814's `KappaJdkSinks.alsoCharges`.

Only the last was routed through the literal-surface refiners. The others went straight into the effect
set, so a benign literal of the same effect certified them.

**Executed against a local S3 endpoint.** `s3.getObject(req, path)` wrote a caller-chosen file and
`putObject(req, path)` read and uploaded one. Beside a benign `Files.writeString`,
`allow Fs in <unit> <benign>` exited 0. The credential chain read a credentials file named only by
configuration, under the same gate. Measured statically: `allow Net` beside the chain, and `allow Exec`
beside `Git.open`/`FileRepositoryBuilder.build`, each exited 0.

**The fix.** Each of those calls now goes through `effectMetadata` and `extractLiteralSurfaces`.
`markUnnamedSideCharge` then marks what the call cannot name:
- `Fs` is marked unless a File/Path operand names it. If one does, R409 judges that operand.
- `Net` and `Exec` are always marked. No side charge names its endpoint or program in source.

**Direction: `incomplete` added only.** A/B vs `6fde089`, REACH = `R925SIDE`:

| corpus | REMOVED | rows gaining `incomplete` | reach |
|---|---|---|---|
| 372 lib | 0 | 2,050 (Exec 2,024, mostly jgit; Fs 22; Net 11) | 70 sites, 5 jars |
| 452 census | 0 | 7 | 40 sites, 3 jars |

No effect was added or lost.

**The declarative sibling.** A Feign or `@HttpExchange` client call is `Net` to the endpoint named in its
interface's annotation. That `Net` is added after the refiners have run, so a sibling literal certified it.
Statically, `allow Net in <unit> good.example` exited 0 over a `@FeignClient(url = "https://evil.example")`
call. It now marks `incomplete: ["Net"]`.

| corpus | REMOVED | rows gaining `incomplete: ["Net"]` |
|---|---|---|
| 372 lib | 0 | 1,778 |
| 452 census | 0 | 0 |

### ⚠ SOUNDNESS R814 (+R812) FIXED: JDK members that really perform an effect are charged — the κ grant had certified them pure

**What went wrong.** The κ covered-prefix grant (`java`, `javax`, `jdk`, `com.sun`, …) treats an
unmodelled JDK member as PURE, with no `invisible` and no advisory. R812 was one instance, executed:
`new ProcessBuilder(..).redirectOutput(new File("/tmp/benign", child)).start()` wrote outside
`/tmp/benign`, and `allow Fs … /tmp/benign` exited 0 on the unit and its caller, and `deny Fs` exited 0
on the sink alone. `redirectOutput` is charged `Exec` and the file is opened by `start()`, so the file
never reached an `Fs` guard. Measured the same way: `Font.createFont(int, File)`,
`KeyStore.getInstance(File, …)`, `StreamResult(File)`, `ImageIO.read(InputStream)` (it writes a cache temp
file), `FileSystemView.createNewFolder`, `ImageIcon(String)`, `Recording.dump(Path)`,
`Collections.shuffle`, `URL.hashCode()` (it resolves the host), `UnicastRemoteObject.exportObject` (it
listens). Every one was silent at HEAD. Every one was executed and really did the thing.

**How the members were found.** They were derived mechanically, not from memory:
- **E1.** Every public/protected member of every public type in the 227 unqualified-exported JDK 21
  packages that takes, or is invoked on, a `File`/`Path`/`FileDescriptor`/`URI`/`URL`. That is 532
  members. Each was asked of the ENGINE: a synthetic consumer calls it and is scanned. 320 were uncharged,
  and every one was decided. 114 are charged now. The other 206 are path, URI and URL algebra, value or
  parameter objects whose terminal is already charged, interfaces with no JDK implementation, or a
  working directory (executed: no syscall).
- **E2.** A JDK-internal call-graph reach from every call the classifier itself charges, plus the I/O
  natives, joined with the 824-jar corpus' call sites. Most of its residue is the JDK reading its own
  installation, class loading, and socket-option accessors, all left uncharged by design. It added what
  E1 cannot see: the ImageIO cache writes, `isReachable`, RMI export and socket factories, the JMX
  connector server, and `Collections.shuffle`.
- **A descriptor pass for `Rand`.** Members taking a `Random`, `SecureRandom` or `RandomGenerator`.

Ground truth is an EXECUTED SecurityManager oracle. It records the `checkRead`/`checkWrite`/
`checkConnect`/`checkListen` the JDK makes before each syscall, and it is calibrated on controls that
stay silent. Across the whole 44,195-member API surface, HEAD vs this build: **217 members newly carry
an effect, 11 gain a second one, 0 lose anything.**

**What changes.**
- `KappaJdkSinks.charge` runs LAST in each classifier bucket, so it can only turn a `null` into an
  effect.
- `KappaJdkSinks.alsoCharges` co-emits `Fs` beside `Exec`/`Net` on the `ProcessBuilder.redirect*(File)`
  setters, `Desktop.open/edit/print/browseFileDirectory(File)` (each stats the file first) and
  `SimpleFileServer.createFileServer`. It is routed through the same two refiners as a classified
  effect, so the File is judged by the R409 locator guard.
- The existing `DocumentBuilder.parse(File)` co-emission gets the same locator refiner. `parse(f)` on a
  caller's File beside a benign literal passed `allow Fs` at exit 0.
- Members whose destination no typed operand names are now marked `incomplete: ["Fs"]`: ImageIO cache
  files, a temp font file, a chooser's default directory, and an image input passed as `Object`.
- `URL.hashCode()` attributes its receiver's host like `openStream()` does.

**Some charges ARM rather than perform.** `Redirect.to(File)` and `redirectOutput(File)` are written by
`start()`, `BodyHandlers.ofFile` by `HttpClient.send`, and `KeyTab.getInstance(File)` is read by
`exists()`/`getKeys()`. They are charged where the locator is visible, for the reason SPEC §1 ⟨0.32⟩
gives for `Exec`.

**Direction: concrete effects added; nothing removed.** Every new charge was audited per member (the
oracle). The corpus sites were audited one stratum per member: 43 members and 279 sites in the 372 jars.
`bin/corpus-ab.py`, REACH counted with `CANDOR_R814_DEBUG`:

| arm | corpus | REMOVED | rows gaining a concrete effect | effect values lost | REACH |
|---|---|---|---|---|---|
| HEAD → this | 372 lib | 0 | 29,930 (1.80%) | 0 | 279 sites / 71 jars |
| HEAD → this | 452 census | 0 | 8,352 (0.64%) | 0 | 290 sites / 59 jars |
| 0.39.3 → this | 372 / 452 | 0 / 0 | 29,930 / 8,352 | 0 / 0 | — |

- **One site drives most of the 372 figure.** jOOQ `MiniJAXB.getSchema` calls `SchemaFactory.newSchema(URL)`.
  That puts Net on 33,905 rows of jOOQ's already-merged call graph. The rows already carried
  Db/Fs/Rand/Log/Unknown. The URL is usually a classpath `jar:`/`file:` URL, and the label follows the
  existing URL→Net rule.
- **Jar-scope `deny` flips:** 5 of 372 jars and 4 of 452. Each traces to a genuine site:
  - `Collections.shuffle` in arangodb, junit, kotlinx-coroutines and kafka;
  - ImageIO's stream cache in spring-ai;
  - `StreamResult(File)` in jempbox;
  - byte-buddy's `URL.equals/hashCode` in assertj-db;
  - jOOQ, above.
- **`fs` kind withdrawn on 52 / 41 rows.** A newly reached `Fs` whose read/write kind is undetermined
  poisons the kind, as `effectMetadata` requires. It is not a lost effect.
- **Pins changed:** `HelpersTest` pinned `ImageIO.read(InputStream)` as pure. That pin is now reversed,
  on execution.
### ⚠ SOUNDNESS R926 FIXED: every operation of an AWS SDK service client is charged `Net`, not only 22 verbs

**What went wrong.** `Net` was charged on a `*Client` member only when its name began with one of 22 verbs
(`get`, `put`, `list`, `create`, `delete`, `send`, …). Cognito's `adminInitiateAuth`, `adminGetUser` and
`globalSignOut` matched none. EXECUTED with the real `cognitoidentityprovider-2.31.70` client against a local
listener: each POSTed (`X-Amz-Target: AWSCognitoIdentityProviderService.AdminGetUser`, …) while `deny Net` exited
0 on the unit and its caller. The package is not κ-covered, so the call was disclosed `invisible` — which arms
no policy.

**It was not seven verbs.** Each SDK jar names its own operations (one generated `<Op>RequestMarshaller` per
operation). Censused against that list, the verb rule left uncharged **585 of 2,862** operation members over 8 v2
services (cognito-idp, dynamodb, iam, kms, s3, sns, sqs, sts) and **10,700 of 46,971** over 376 v1 services:
DynamoDB `transactWriteItems`/`batchWriteItem`/`executeStatement`, S3 `headObject`/`completeMultipartUpload`,
STS `assumeRole`, every `tag`/`start`/`attach`/`associate`. And the verb rule's pure carve-out
`getEndpoint` is a real operation of Pinpoint and IoT Device Advisor.

**The fix reverses the direction, as R920 did for Db.** A derived rule, consulted only after every hand rule
declines: every member of a public service `*Client` type is `Net`, except a list of 54 names that are no
operation — the v1 `AmazonWebServiceClient` and v2 `SdkClient`/`AwsClient` members, the census's declared
non-operations (`shutdown`, `waiter`, `utilities`, …), static factories, and the generated clients' internal
helpers. None of the 54 is an operation of any of the 384 jars. An omission over-charges; it cannot certify.
The SWF Flow framework's decision-builder `*Client` types are excluded (they are not service clients). Like
R920's, the derived charge keeps the call's `invisible` package.

**Measured.** Census after the change: 649 (v2) and 10,700 (v1) operation members newly charged, 0 operations
left uncharged, 0 existing charges changed; the only new charges not on the operation list are 67 S3-v1
members (the hand-written client has no marshallers; each is an S3 request — `setBucketPolicy`, `headBucket`,
`initiateMultipartUpload`, …), EC2 `dryRun` and the buffered SQS client's `flush`, all requests. Gates:
`deny Net` 0 -> 1 on 4 executed units/callers; `serviceName()`/`close()` stay 0. Corpus A/B (7 AWS jars of the
372): 244 rows changed, REMOVED 0, no field lost; 240 gain `direct` Net on rows already `Net`, 8 paginator
overloads gain `Net` beside their `Unknown`. 452-jar corpus: no reach. Direction: adds a concrete effect; every
new charge was checked against the operation list rather than priced by a band.

**Not changed here:** the verb rule still charges v1 async `getExecutorService()` (a field read) — a
pre-existing over-charge. v1 service INTERFACES (`AmazonS3`) are still not charged (reverted in 0.8.3 for
`AmazonS3URI`); a call typed that way stays `invisible`. Waiter types (`S3Waiter.waitUntil…`) are not covered.

### ⚠ SOUNDNESS R923 FIXED: an effect charged through a METHOD REFERENCE reaches the locator guards

**What went wrong.** The reference branch of `handleInvokeDynamic` classified the target and added the effect;
no masking guard ever saw it. EXECUTED: `names.stream().map(db::getCollection).forEach(MongoCollection::drop)`
dropped the named collections, and `files.forEach(File::delete)` deleted a file outside `/tmp/benign`, while
`allow Db in <fn> users` / `allow Fs in <fn> /tmp/benign` exited 0 beside a benign sibling. The lambda spelling
of each exits 1. Wider than the row: `Fs`, `Net` and `Exec` references were equally unguarded.

**Fix.** A reference has no operand at its site — the receiver of an unbound reference and every argument come
from whoever invokes it — so an `Fs`/`Net`/`Exec` charge marks the surface incomplete outright, and a `Db` charge
does unless the member touches no data (the same predicate as the call path, below).

**Measured.** Gates 0 -> 1: `mref`, `mrefRt` (Db), `fsRef` (Fs), executed; `jedis::close` stays 0. Corpus A/B:
adds `incomplete` only — 372 jars: Db 152, Fs 131, Net 118, Exec 9 rows (within the combined figures below);
reach 838 / 92 sites.

### ⚠ SOUNDNESS R924 (+ R921, R922) FIXED: a non-SQL Db call with no object operand still touches data

**What went wrong.** R794 exempted every Db call with no object operand, on the ground that `close()`/`ping()`
name nothing. EXECUTED against redis:7 and mongo:7 beside a benign `users` query, each of these did the operation
while `allow Db in <fn> users` exited 0 on the unit and its caller: `jedis.swapDB(0, 1)` and `flushAll()` (the
whole keyspace), `db.drop()` (a whole database), `coll.drop()` on a handle passed in (R924);
`dep.secrets(db).drop()` and a runtime name chosen inside a chained dependency (R921); `F.get()` on a bound handle
created elsewhere with a `Long` key (R922). The operand count is not where these calls keep their locator — it is
the receiver, or the whole keyspace — and this engine publishes no key or collection surface for any non-SQL owner.

**Fix — the list is now of what touches NO data.** A first cut listed the four keyless `@keyspace` commands and
marked only those: an allowlist, which left `swapDB`, every handle receiver and `db.drop()` silent. Now a non-SQL
Db call with no object operand marks the surface unless its name is a redis command carrying none of the
`@keyspace`/`@read`/`@write` ACL categories in redis 7.4's own `COMMAND INFO` (168 names; `SYNC`, `PSYNC`,
`CLUSTER GETKEYSINSLOT`/`COUNTKEYSINSLOT`, `DEBUG`, `MONITOR` taken back out because they expose data), or a
connection/transaction lifecycle member (`close`, `getConnection`, `begin`/`commit`/`rollback`, pipelines,
`opsFor*` handle factories). JDBC/JTA plumbing owners (`javax.sql`, `javax|jakarta.transaction`, Spring tx) are
excluded: their statements are judged where they run. Measured on the way: without that exclusion,
`ds.getConnection()` + `SELECT … FROM users` failed `allow Db in <fn> users` — now pinned in `test/smoke.sh`.

**Measured.** Executed fixture: 11 of 11 `allow Db` gates 0 -> 1 (R924 swap/wipe/dbDrop/callDbDrop/collDrop, R921
depDrop/depChosenDrop, R922 readF/callReadF, R923 mref/mrefRt); controls `ping`, `close`, a users-only function and
the JDBC idiom stay 0, and `deny Db` bites each control. Combined corpus A/B against `6ca7d25` (R920 + this +
R923 + R926): 372 jars ADDED 17, REMOVED 0, CHANGED 8,671; 452 jars ADDED 11, REMOVED 0, CHANGED 7,771. Field
losses: one `Unknown[dispatch]` per lettuce version (accounted under R920), nothing else; `invisible` lost: 0.
`incomplete[Db]` added: 5,289 / 4,323 rows, **0 of them on a row with `tables`** — so no table-certified function
loses its `allow Db` certification in either corpus. Direction: adds `incomplete` only. Of the 1,943 operand-free
marks in the 372 corpus most sit on Db charges the classifier already makes on library internals (Jedis
`checkIsInMultiOrPipeline` 775, Redisson JCache accessors, repository getters) — an over-mark on an existing
over-charge, loud, inside the client libraries' own scans.

### ⚠ SOUNDNESS R920, second half: a derived Db charge keeps the `invisible` package it sits on

The first cut of R920 let a `DbClientSurface` charge clear the κ ledger for that call, which deleted an
`invisible` package from 5,404 rows of the 372-jar corpus. The table vouches that a member reaches the client's
wire — for unlisted and future members by default — not that the wire is all it does (the Mongo driver body
behind `drop()` also connects, reads credentials and can fork `mongocryptd`). Replacing a hedge with a confident
answer is a silent under-report even where no gate flips (SPEC ⟨0.39⟩: a mechanism that makes reports better must
not make silence cheaper). Now a call charged ONLY by a derived surface (`Classifier.chargedOnlyByDerivedSurface`)
is charged and stays on the ledger; a hand-listed verb (`Jedis.get`) is unchanged. A/B against `6ca7d25`: rows
losing an `invisible` package 5,404 -> **0** (372 jars) and 0 (452 jars), with the same 3,334 Db gains. The partition
script that counts it found the 5,404 on the first cut, so it can fire. Pinned in `test/smoke.sh`
(`app.K.dbDrop Db inv=com.mongodb.client`, with `Jedis.get` as the not-ledgered control).

### ⚠ SOUNDNESS R920 FIXED: Db client members nobody listed are charged, from a table derived from the clients' bytecode

**What went wrong.** The classifier listed Db VERBS per client, so every member nobody listed read as pure.
Executed against mongo:7 and redis:7, each of these did the operation while `deny Db` exited 0 on the unit and
on its caller (v0.39.3 and `2a658d6`):
- `MongoDatabase.drop()` and `createCollection("made")`;
- Redisson `RMap.clear()` and `RAtomicLong.incrementAndGet()`;
- Jedis `JedisPooled.del("victim")`, which is the main Jedis 4+ API. `UnifiedJedis`, `Pipeline` and
  `Transaction` were not charged at all.

Redisson and Spring Data Redis's connection layer are worse than the rest. Their packages are κ-covered, so an
unlisted member was certified pure with nothing disclosed. In the other clients, the miss was disclosed
through `invisible` but did not fail `deny Db`.

**The fix is a rule, not a longer list.** `DbClientSurface` is generated by `soundness/db_surface/derive.sh`
from the client jars. A handle type is one reachable from the client's entry type (`MongoClient`,
`RedissonClient`, `JedisPooled`…) through member return types and in-family supertypes, with at least one
member whose implementation reaches the client's wire choke point over a CHA call graph. On a handle type
every member is Db, except names measured local, which means:
- no overload reaches the choke point;
- no reach goes through an interface with no implementer, or a reflective invoke (both count as wire);
- no overload returns a new lazy handle (a JDK collection, iterator, stream, I/O or reactive type that is a
  live view).

An unlisted or future member is therefore charged, not certified pure. For the two κ-covered families, a
handle-shaped type the table did not measure defaults to Db. The table is consulted only when every hand
rule returns null, so no existing charge or carve-out changes.

Also covered, by rules rather than the generated table:
- Lettuce command interfaces outside `io.lettuce.core.api.` (cluster, pub/sub, sentinel), with the 11 names
  measured local.
- The Datastax `execute*`/`prepare*` verbs on `Session`, `SyncCqlSession` and `AsyncCqlSession`.

**Measured.**
- Examined: 1,792 / 17,134 / 25,248 / 9,582 member signatures in the Mongo, Redisson, Jedis and Spring Data
  Redis APIs. Handle types: 22 / 230 / 124 / 54.
- Executed fixture: 8 of 8 `deny Db` gates flip 0 to 1, on units and callers. The pure controls stay 0
  (`getCollection(..).withReadConcern(..).getNamespace()`, `FindIterable.limit/skip/sort`,
  `getBucket(..).getName()`, `keyCommands()`, `getStatefulConnection()`). Pinned in `test/smoke.sh`; those
  stubs fail 6 of 9 on v0.39.3.
- Corpus A/B (`bin/corpus-ab.py`): 0 rows removed against v0.39.3 or `2a658d6`, and no Db mark or Db effect
  lost anywhere.
  - Against `2a658d6`: 372 jars, 3,334 rows gain Db and 3,280 gain `incomplete[Db]`; 452 jars, 2,380 and
    2,140. All of them are inside the client libraries themselves. Jar-scope `deny Db` flips are 0, because
    each reached jar already had Db on v0.39.3.
  - The first cut also removed an `invisible` package from 5,404 rows; the entry above this one restores every
    one of them (0 removed in the final A/B, both corpora).
  - One `Unknown[dispatch]` (lettuce `RedisCommandFactory.getCommands`) resolves to Db.
- Reach: 9,455 table hits over 8 jars. Of the 1,516 distinct members charged in the corpus:
  - 1,189 measured wire;
  - 291 Lettuce proxy commands;
  - 5 Datastax verbs;
  - 14 lazy views (`getList`, `values`, `listCollections`…);
  - 13 JDK-inherited members that do the operation (`RMap.clear`, `RLock.unlock`, `FindIterable.forEach`);
  - 4 over-charges: `MongoCursor.remove` throws, and `StringRedisConnection.entryIds`,
    `ClusterPipeline.createClusterCommandObjects` and `RedisSentinelConnection.close` are library internals.

**Not changed here:**
- Spring `*Operations` and `*Template` types (`MongoOperations`, `StringRedisTemplate`…) still read
  `Unknown[dispatch]`. That is disclosed, so `deny Db Unknown` catches it.
- Datastax `ResultSet` paging is still unmodelled.
- `declared` on 17 client-library impl rows now lists Db with `inferred` unchanged.

### ⚠ SOUNDNESS R820 FIXED: a literal Mongo collection or Redisson key loaded into a handle is disclosed where the handle runs

**What went wrong.** `db.getCollection("secrets").drop()` beside a benign `SELECT … FROM users` read
`tables: ["users"]` with no `incomplete`, so `allow Db in <fn> users` exited 0, on the unit and on its caller.
Executed against mongo:7 through the real driver, the call dropped `secrets`. Redisson's
`r.getBucket("secrets").delete()` was the same, and it deleted the key on redis:7. The runtime-name twin
(`getCollection(name)`) was already marked. Pre-existing on v0.39.3 and v0.39.2. It was not a regression.

**Why.** For a SQL owner a literal is captured as a table, so `DbHandleFlow` follows only RUNTIME Strings into
a handle. For a non-SQL Db owner nothing is ever captured, so a literal is just as invisible. But the follower
did not take it as a seed. The terminal (`drop()`, `countDocuments()`, `RBucket.get()`) takes no argument, so
R794's per-call mark skips it, and the navigator is not Db.

**The fix only ADDS.** A call on a non-SQL owner that takes a String and returns a type some Db call in the
program runs is now a loader, whether its String is a literal or not. The existing follower marks the frames
that run the handle, as it does for a runtime name: same frame, helper return, field, caller. The v0.39.2
floor and every existing seed are untouched. Two narrowings, each measured:
- Run types only (receivers of a Db call), not types a Db call is handed. A `Bson` filter is not a seed.
- A String operand only. Taking any object operand seeded redisson's `RFuture`-returning calls and put
  `incomplete: [Db]` on 5 redisson pubsub rows that infer no Db.

**Measured.** Executed fixture with the engine as the only variable (v0.39.3, `2a658d6`, this build). Five
units flip `allow Db … users` from 0 to 1: `litDrop`, its caller, a helper-returned handle,
`bktLit` and its caller. `deny Db` is 1 throughout. The controls hold: a literal handle that is loaded but
never run stays at 0, and so does a `users`-only body. Pinned in `test/smoke.sh` with FQN stubs. Those stubs
fail 6 of 9 on v0.39.3 and on `2a658d6`.

Corpus A/B (`bin/corpus-ab.py`) against this build:

| pre arm | 372 jars | 452 jars |
|---|---|---|
| `2a658d6` | 0 added, 0 removed, 0 changed | 0 added, 0 removed, 0 changed |
| v0.39.3 (release jar) | 158,365 added, 0 removed, 12 changed | 83,292 added, 0 removed, 3 changed |

Every v0.39.3 add and change is already in `2a658d6` (the `2a658d6` arm is empty). None of the 15 changed
rows touches Db.

Reach is 0 in both pools, because library code names its collections at run time. So the A/B is the
fabrication control only, and the evidence for the fix is the executed fixture.

**Residuals, not fixed here:**
- A handle built from a literal INSIDE a chained dependency and returned with no String crossing the
  boundary (`dep.secrets(db).drop()`). The dependency's row is `[]`. Runtime names inside a dependency
  behave the same way.
- An Object-typed key navigator (`boundValueOps(K)`) whose handle runs in another frame. The load frame is
  marked by R794.
- A method-reference navigator (`map(db::getCollection)`). Literal and runtime both stay silent.
- Whole-database zero-argument calls (`jedis.flushAll()`, Lettuce `flushall()`) carry no locator, and
  R794 exempts them.
- `MongoDatabase.drop()` is not classified, so `deny Db` exits 0 over it.

### ⚠ SOUNDNESS R533 (java half) + R919 FIXED: a dispatch on a chained interface that nothing implements discloses `Unknown`, and an all-pure one stays pure

**What went wrong.** `int go(Handler h) { return h.handle(); }`, where `Handler` is an interface from a
chained dependency and nothing in either scan implements it, read `[]` with `dispatchesOn` only. `deny Fs`
and `deny Unknown` exited 0, while the implementor a plugin supplied at run time wrote a file (executed).
The same source scanned as one tree reads `Unknown[dispatch]`, which SPEC §4 requires. Underneath it was
R919: the producer dropped a union entry whose implementers are all pure, so "every implementer is pure"
and "nothing implements this" were the same bytes on the wire. The consumer could only silence both
(R533) or hedge both, and hedging both reds PART 92 `c12_consumer_pure_only_union`. Rust measured that
over-disclosure and rejected it (R608), and closed R533 with both halves (R608 + R609). This does the same.

**Two halves, and their directions.**
- **Producer (R919): adds rows.** A pure-only implementer set is published as an `interfaceUnion` entry
  with `inferred: []`. A ZERO-implementer abstraction still publishes nothing. Neither does a union whose
  implementers carry `incomplete` but no effect. The loader would admit that entry as a `crossDeps` hit,
  and a hit skips the disclosure a miss falls through to.
- **Consumer (R533): adds `Unknown` only.** The untyped-receiver disclosure no longer requires an
  effectful same-signature body elsewhere (conjunct 5). It fires unless a trusted chained report
  published a pure-only union for that exact key. Conjunct 5 is kept as an OR, so every site that
  disclosed before still does.
- **Pure entries never enter `crossDeps`.** The loader reads them into their own set, so they cannot
  produce a join hit. A guard pins that a foreign pure-only union leaves the unchained owner's
  `invisible` intact (R764's shape). Honestly stated: routing the entries into `crossDeps` on purpose did
  not red that guard either. java's ledger does not hinge on the hit, so the test is a regression pin,
  not a proven catch.

**Measured.** PRE = `62046b1` (before any R533 change), POST = this build, with the same engine on the
producer and consumer side. REACH was counted with `CANDOR_R533_DEBUG` markers.
- **8 real chained pairs** (jackson, logback, HikariCP, jul-to-slf4j, httpclient 4/5, okhttp, s3):
  - 164 of 45,200 analysed consumer units newly carry `Unknown` (0.36%).
  - 0 rows lose an effect, an `incomplete` or an `invisible`.
  - Reach: 258 new hedges, and 368 hedges declined on a pure-only key.
  - Bare `deny Unknown` flips: 164 at function scope, 0 of 153 packages, 0 of 8 jars.
  - The consumer-only form flipped 337 functions and 2 packages.
- **Standalone 372 + 452 jars:**
  - ADDED 138,174 and 65,863 rows, REMOVED 0, CHANGED 0.
  - ADDED equals REACH exactly, and every added row is an empty `interfaceUnion` entry.
  - That is 9.2% and 5.4% row growth, mostly AWS SDK builder interfaces and hibernate. It is wire bytes,
    not a verdict change.
- **Generated chained census (305 entries):**
  - 1,639 probes move, all toward `Unknown` (624 were ABSENT, 1,015 were pure).
  - 0 lose anything.
  - Every probe there is a dispatch, so its 4.1% is all reach, not real-code cost.

PART 92 java-only after this change: `c3`, `c4` and `c12` stay OK. `c9_consumer_zero_union` passes, so its
java XFAIL line in `candor-spec/conformance/gen_chained_dispatch.py` must be retired. That edit is in
candor-spec, not here.

**Tests.** The two c12/c3-shape guards keep their meaning: `CrossScanBoundaryTest`'s `Store.label` and
`InterfaceUnionTest.aPureDepInterfaceStillReadsPureAcrossTheBoundary` both still read pure. Three tests
change on purpose:
- Two `InterfaceUnionTest` producer tests asserted that a pure-only union publishes NOTHING. They now
  assert it publishes no EFFECT, as R609's tests did in rust.
- `ChainedDispatchUnionTest`'s middle package now hedges. Its fixture has ZERO implementers, so it is the
  c9 shape. Its javadoc said "all pure", but that predates the fixture.

**Not fixed: the abstract-CLASS twin (R917).** `goAbs(AbsH h)` over an abstract dependency class with no
subclass is still ABSENT. No wire fact tells an abstract dependency-class member from a concrete pure
one, and the new test pins that as the residual.

### ⚠ SOUNDNESS R813 FIXED: a `File` subclass's receiver names its file

**What went wrong.** R409's masking test asks whether an `Fs` call names a file the gate cannot see. For the
receiver it read only the exact owners `java.io.File` and `java.nio.file.Path`. `f.delete()` on a
`class DirFile extends File` compiles with owner `DirFile`, which the classifier charges `Fs` through the
supertype walk, so the test saw no locator. A benign sibling literal then certified the function:
`allow Fs in <fn> /tmp/benign` exited 0 over an executed delete of a caller-chosen file.

**The fix asks the hierarchy.** A receiver or argument type is a locator when it is `File` or `Path` or a
subtype of either, read from the project's classes, a chained dependency's hierarchy sidecar, and the JDK.
The test can only turn "no claim" or "determined" into "not determined", so it only ADDS `incomplete[Fs]`
marks. R799's path-value walk keeps the exact list on purpose: widening there would remove marks.

Corpus A/B (372 + 452 library jars): 0 added, 0 removed, 4 rows changed, each gaining only
`incomplete: [Fs]`, with `inferred` unchanged everywhere. All four were read in bytecode and are genuine:
- jgit 6.9 and 6.10 `Pack.toString` calls `packFile.length()` on a field-held `PackFile`.
- derby `DirFile.releaseExclusiveFileLock` calls `this.exists()` and `this.delete()` on its runtime path.
- derby's `StorageFile.releaseExclusiveFileLock` is the interface union that inherits that mark.

Residual, not this row: a `File` subclass declared in a CHAINED dependency gets no `Fs` charge at all at
the consumer, so this test is never reached there. That is the vein-D sibling of R868.

### ⚠ SOUNDNESS R796 FIXED: every JAX-RS and Micronaut request designator now roots its handler

**What went wrong.** The entry-point list carried six of JAX-RS's seven designators. `@OPTIONS` was missing,
and so were Micronaut's `@Head`, `@Options`, `@Trace`, `@CustomHttpMethod` and `@Error`. Root status is the
only gate on R17's disclosure (an entry point reading a container-supplied stream reports `Unknown`), and the
container is the only caller of a handler, so nothing downstream could recover it. An `@OPTIONS` handler
draining its injected `InputStream` was ABSENT from the report: `deny Unknown` exited 0 over a body that,
executed, read a caller-opened file. `@GET` on the identical body exited 1.

**The fix is a rule, with the list kept as its closure.** A designator is any annotation type
meta-annotated `@HttpMethod` (JAX-RS) or `@HttpMethodMapping` (Micronaut). Both markers are now in the list,
and the engine's existing meta-annotation walk applies them, so a team's own designator (a WebDAV
`@PROPFIND`) roots when its type is in the scan. The API jars are normally NOT in the scan, so the walk
cannot read the standard designators' own meta-annotations; their names stay listed as the rule's closure
over `jakarta.ws.rs-api` 3.1.0 and `micronaut-http` 4.5.1, both enumerated from bytecode (7 and 10).

Matching is by substring, and the new Micronaut entries end in `;`: `micronaut/http/annotation/Head` would
also match `@Header`, which targets METHOD on declarative clients and is not a route. Pinned in both
directions by `R796DesignatorRootingTest` (removing the `;` turns the `@Header` control red).

Who sees a different verdict: a project with an `@OPTIONS`, Micronaut `@Head`/`@Options`/`@Trace`/
`@CustomHttpMethod`/`@Error`, or custom-designator handler. Each such handler is now an entry point, and one
that reads its injected abstract stream now carries `Unknown`, as does its caller. Corpus A/B (372 + 452
library jars): 0 added, 0 removed, 0 changed. Reach is 0, because no library jar contains such a handler;
the only references to these annotations are their own declarations. So the A/B is the fabrication control
only, and the evidence for the fix is the fixture.

Residual, not changed: a custom designator declared in a jar outside the scan is unresolvable, as before.
### ⚠ SOUNDNESS R868 (java) + R916 + R869 FIXED: a chained consumer reaches the members a dependency type INHERITS, and a generic override through its bridge

**What went wrong.** Executed, three shapes, all silent when the dependency is chained:
- **R868.** A dependency declares `class BaseO { void m() {Fs} }` and `class SubK extends BaseO {}`. The consumer's
  `u(SubK s) { s.m(); }` compiles to `invokevirtual dep/SubK.m()V`, and no entry is keyed there. The row was
  ABSENT, and `deny Fs` and `deny Unknown` both exited 0, over a call that wrote a file. The same holds for
  an interface `default` inherited by a dependency class, for `super.m()` from a consumer subclass, and for an
  inherited static. The one-tree scan reads `[Fs]`.
- **R916.** The same walk, ending in the JDK. A dependency has `class MyOut extends FileOutputStream {}`, and
  the consumer calls `o.write(1)`. The row was ABSENT, while the one-tree scan reads `[Fs]`. When run, the file
  got one byte.
- **R869.** A dependency has `BaseG<T>.m(T)` overridden by `SubG.m(String)`. The JVM dispatches the consumer's
  `g.m("x")` to `SubG`'s synthetic bridge `m(Object)`, and the report never keyed that bridge. The consumer
  read `[Fs]` and `deny Env` exited 0. The bounded generic (`<V extends CharSequence>`) behaved the same way.

**The fix.**
- **Consumer: walk UP (`Candor#depUpWalk`).** When the static owner is a type a chained hierarchy sidecar
  named, and no entry its owning package published answers the key, walk its supertypes in JVM resolution
  order:
  - join each chained entry on the way, and stop at the first the owning package published;
  - charge a classpath-readable (JDK) supertype's classifier rule through the same routing as the R131
    external walk. A whole-owner rule such as `FileOutputStream`'s fires only for a member that type really
    declares, read off its bytecode;
  - **ADD `Unknown[dispatch]`** on a supertype that is neither chained nor loadable. This is SPEC ⟨0.40⟩'s
    structural MISS rule.

  The walk applies to `invokevirtual`, `invokespecial` and `invokestatic`. It is NOT applied to
  `invokeinterface`: an absent interface key also means "every implementor is pure" (ARM 1 omits that
  union), and the inherited-default case is already disclosed by `untypedDepReceiver`. The walk is additive,
  and R867's DOWN walk is unchanged and unioned with it.
- **Producer: publish generic bridge descriptors (`ReportWriter#appendBridgeRows`).** The method index
  collapses a bridge onto the declared method's node, so its descriptor was never published. Each bridge
  whose PARAMETERS differ from the declared method's is now published as its own row: a synthetic
  `interfaceUnion: true` row with its own `fn` (`dep.SubG.m(java.lang.Object)`) and the node's content.
  Covariant-return bridges are not published, because R867's covariant match already reaches them.
  Existing rows do not move, and ⟨0.21⟩ `analyzed` is unchanged.
- **A bridge row answers EXACT-KEY lookups only (`DepFn#isBridgeRow`).** Every by-name or by-signature
  index keeps its pre-bridge shape: `untypedDepReceiver`'s conjunct 5, the hand-off and reentry joins, and
  R867's covariant index. Before this was restricted, the first cut manufactured `Unknown[dispatch]` on 759
  standard-arm consumer rows (amqp-client `Command.getMethod`, a PURE covariant implementor).
- **A FOREIGN union does not stop the walk (`DepFn#ownerDeclared`).** A third package's ⟨0.39⟩ union keyed
  under a type that only inherits the member is not that type's declaration. Ownership is decided by the
  producing report's OWN hierarchy-sidecar types, not by package, because packages split across jars.
  Before the fix, `dep2.D2 extends dep.SubKD` overriding an inherited `m` made the consumer drop `BaseO.m`'s
  `Fs`.
- **Bridge rows do not move R867's fan-out bound.** The first cut counted the newly-findable bridged
  overrides into `CHA_FANOUT_LIMIT`. Its corpus A/B caught this: 8 rows LOST a concrete effect (for example
  jackson-databind's `StdSerializer` lost `Clock`/`Log`), because a site that used to UNION its overrides
  crossed the bound and read a bare `Unknown`. The bound is now priced on the matches R867 made: exact
  non-bridge keys, then its covariant match, then bridge rows. Bridged overrides that would cross the bound
  are replaced by an ADDED `Unknown[dispatch]`, the R530b trade. This is pinned by
  `bridgeRowsCannotPushAnOverrideUnionPastTheBound`.

**THE ACCEPTED FABRICATION.** This is SPEC ⟨0.40⟩ §2, "the walk reads absence as 'may be inherited'"
(SPEC.md:655-664 at candor-spec 305f2bb). A PURE override publishes no row, so the walk passes it and
charges the next body up:
- `SubP extends BaseO { void m() {} }` is charged `Fs`;
- `MyOutP extends FileOutputStream { void write(int) {} }` is charged `Fs`;
- so is a pure override at an intermediate level.

R867 pinned the opposite (`aPureOverrideAtTheStaticOwnerIsNotChargedTheBaseBody`). That pin is now
`aPureOverrideAtTheStaticOwnerIsChargedTheBaseBody_licensedByV040`, and it cites the clause. Removing the
fabrication needs a member manifest (rung B). The §2.2 callgraph sidecar is NOT that manifest: it keys a
uniquely-named member by its bare name, so `OvK { m(int) }` plus an inherited `m()` would read as "declares
m" and the walk would stop silent. The MISS rule makes a matching trade: a dependency type that declares a
pure override of a member inherited from an unchained library reads `Unknown`.

**Residuals.**
- The GraalVM native image cannot load JDK method tables, so a frontier member under a whole-owner rule
  (R916's shape) stays silent there while the jar charges it.
- A chained report with no hierarchy sidecar is not walked.
- A bridge row republishes its NODE, and the method index merges every same-name synthetic method into
  that node. So a bridge forwarding to a different method (2,027 of 12,404 in the reach arm) and a Kotlin
  `$default` or Groovy synthetic overload (1,106) are published with a SUPERSET of their own effects.
  That is the over-charge the node's own row already carries.

**What it costs, measured.** Corpus numbers, POST against 15bbc57:
- **Standard chained arm.** ConsumerGen calls only the members an abstract type DECLARES, so it never
  exercises an inherited member. Every one of its walk firings is the licensed fabrication or a false MISS:
  bytecode-audited 1,815 pure-override joins, 51 abstract re-declarations and 2,501 false misses.
  - At the unit scope: 289 units of 40,540 newly fail `deny Unknown <unit>` (0.71%, under the 1.5% band).
  - 5 of 305 consumers newly fail an unscoped `deny Unknown`.
  - 211 (unit, effect) pairs newly fail a concrete `deny E <unit>`, all over pure overrides.
- **Reach arm.** Every inherited member of every public class is called:
  - 447,369 of 497,653 UP joins are GENUINE (the nearest JVM declaration, from bytecode);
  - 141,325 of 182,348 misses are genuine;
  - 2,971 of 3,264 JDK charges are genuine;
  - the rest are the licensed fabrication.
- **452-jar standalone census.** ADDED 17,429 bridge rows, REMOVED 0, CHANGED 0.

The full A/B and audit tables are in the commit message.

### ⚠ SOUNDNESS R867 FIXED: a call on a chained dependency's class now reaches that dependency's own subclass overrides

**What went wrong.** A dependency declares `class BaseO { void m() {Fs} }` and its own
`class SubO extends BaseO { void m() {Env} }`. A consumer chained onto its report calls `b.m()` on a `BaseO`
parameter, a factory result or a factory-bound local, and at run time that is a `SubO`, so the program reads
the environment. The join keyed the call site's static owner (`dep/BaseO.m()V`), found `BaseO.m`'s row and
stopped. The consumer read `[Fs]`, and `deny Env` and `deny Env Unknown` both exited 0. The same source
scanned as one tree reads `[Env, Fs]`. The dependency's hierarchy sidecar was already loaded, but it was
only ever walked UP, never DOWN. Pre-existing on v0.39.2 and v0.39.3. Pinned four-way as conformance PART 94.

**The fix is on the consumer, and it only ADDS.** At an `INVOKEVIRTUAL` on a type a chained dependency
declared, the consumer walks the hierarchy sidecar DOWN and joins each subtype's own published override.
A provably-exact receiver (`BaseO b = new SubO()`) joins the body its type runs instead. The producer's row
for a concrete member is unchanged: it is a true claim about that body, and widening it would charge
`super.m()` (INVOKESPECIAL) and `new BaseO().m()` with overrides the JVM never runs.
`InterfaceUnionTest`'s concrete-method row recorded measuring exactly that and refusing it. That row is now
flipped to closed.

What it does not do:
- It walks only owners a chained hierarchy sidecar NAMED (`[]` included; see R860). So a dependency's
  `InputStream.read()` override is never charged to the consumer's `in.read()`.
- It leaves `INVOKEINTERFACE` alone, because the producer's union already answers interface members.
- Past `CHA_FANOUT_LIMIT` overrides it discloses `Unknown[dispatch:<owner>.<m>]`, as the one-tree scan does,
  instead of unioning them.
- A COVARIANT-RETURN override is reached through the bridge the report never keys. The match needs a
  single, bare-qual'd same-name member, IDENTICAL parameters, and a return that is provably a subtype.

Residuals, named rather than fixed:
- **A generic-PARAMETER override** (`BaseG<T>.m(T)` -> `SubG.m(String)`) still reads as before. The report
  cannot tell its bridge from a subclass OVERLOAD. A wider match was built and audited against bytecode over
  the corpus: 141 genuine bridges and 51 overloads the JVM never dispatches to, a 26% fabrication rate. So it
  is not made. Closing it needs the producer to publish the bridge's descriptor.
- **An INHERITED member called through a dependency SUBTYPE** (`SubK s; s.m()` where SubK inherits `m`) is
  still ABSENT. This is pre-existing and was found while attacking this row's siblings. The obvious walk UP
  fabricates on a PURE override at the static owner, because a pure body publishes no row. Separating the
  two needs the report to say which members a type declares.

Over-approximations it accepts (each one charges, never hides):
- a package-private member "overridden" from another package is unioned, the same as the one-tree scan does;
- an exact receiver can skip a PURE override three levels down.

A/B: see the commit message.

- jbang catalog points at the v0.40.0 jar (`jbang-catalog.json`).

## [0.39.3] — 2026-09-30

- `jbang-catalog.json` points at the v0.39.3 release jar.

### ⚠ SOUNDNESS R840 + R833 + R834 FIXED: the v0.39.2 `Db` mark is restored as a FLOOR, so no shape v0.39.2 discloses goes silent

**What went wrong.** R825 (below) replaced the 0.39.2 mark with `DbHandleFlow`, a forward follower of query
handles, and called it fail-closed. It was not. Its non-marking rules are each correct only if some list is
complete, and none is:
- the terminal classifier (jOOQ `stream()`, `collect()` and `executeAsync`; Hibernate `uniqueResultOptional`,
  `getResultStream`, `getSingleResultOrNull` and `getResultCount` are not charged `Db`);
- the carrier set (`CompletableFuture.complete` runs dependents);
- the handle-capable field types (a generic `Box<T>` held in a field, a `SoftReference`).

It also did not fan out through `java.util.*` declarations to project implementors (a project `Map.put`,
`Flow.Subscriber.onNext` or `Observer.update`). And it published nothing for a chained consumer of a
library-stored handle.

A re-review EXECUTED the jOOQ shapes on H2 through real jOOQ 3.19, and I re-executed them here: each read
`secrets`, and `executeAsync` rewrote it. Every one exited 1 under `allow Db in <fn> users` on v0.39.2 and 0 at
e180c84. The Hibernate shapes were checked by gate only.

**The fix restores the release's own mark, verbatim, as a floor.** A call on a SQL-bearing owner that takes a
`String` with no literal in its window marks its function, whatever the call is and wherever its result goes.
That is exactly the v0.39.2 condition, so a shape the release disclosed cannot go silent.

`DbHandleFlow` stays, and it only ADDS. It marks the frames that EXECUTE a handle loaded somewhere else (a
field read, a helper's return, a callee handed the handle, a lambda capture), which v0.39.2 never marked. It
now marks only a SEEN execution. A handle it loses (a library call, an interface with no implementor, the depth
or CHA bound) is printed for reach and marks nothing (R841: 13 of 22 audited "lost" marks were not query handles
at all). Its seeds are limited to loaders whose result is a type some `Db` call in the program runs or is
handed. Its remaining non-marking rules, and the list each depends on, are stated in the `DbHandleFlow` header.
Beyond the floor they fail SILENT. Five fixtures that attack those rules in an EXECUTING frame (the load happens elsewhere) are silent here
and on v0.39.2 alike.

**Monotone against v0.39.2, measured.**

*Fixtures.* 235 fixtures across the release review, the R794/R819/R824/R825 lanes, R840's re-review and new
attacks, run on v0.39.2, 5f695f9, e180c84 and this build. **0 exit 1 on v0.39.2 and anything else here.** 24
exit 0 on v0.39.2 and 1 here: the executing frames above, the Redis/Mongo owners R794 added, and a classifier
miss R794b fixed.

*Corpus* (`incomplete[Db]` rows against v0.39.2; 0 classes newly skipped):

| corpus | gained, `Db` row | gained, no-`Db` row | new rows | lost | removed rows |
|---|---|---|---|---|---|
| 372 jars | 43,867 | 18 | 1 | 0 | 5 |
| 452 jars | 20,111 | 8 | 0 | 0 | 6 |

Nothing that was hedged on v0.39.2 is unhedged here, and no row loses `Db`. The 11 removed rows are R799's
(`Fs`, not `Db`): pure path predicates (`FilePathDisk.isAbsolute`, `Parseable.relativeTo`,
`FileResolver.isUnreasonableName`) whose only content was an `incomplete[Fs]` hedge. **Gate flips against
v0.39.2: 0 either way, and that is not evidence.** Only 2 rows in 1.5M are certifiable under `allow Db`.

**Where the added disclosure comes from**, by ablation over the same corpora:

| source | 372 jars | 452 jars |
|---|---|---|
| R794's effect-keyed mark (every Redis, Mongo, Cassandra and other `Db` owner) | +43,838 | +20,096 |
| the partial-literal fix (R825) | +11 | 0 |
| `DbHandleFlow` | +37 | +23 |

Of the follower's 24 direct new marks, I read every one. 16 are real executions of a runtime-loaded
statement: pgjdbc-benchmark `InsertBatch`, dbunit, Exposed's `JdbcPreparedStatementImpl`, groovy-sql
`BatchingStatementWrapper`, and a Hibernate `executeUpdate` reached through `IdentityMap.forEach`. 6 exist
because the classifier charges `Db` on `PreparedStatement.getConnection()` (R821's class) or on a Spring Data
Cassandra lambda. 2 are Spring Data Mongo aggregations whose pipeline may not be caller-chosen.

Against analysed units the total is 1.90% (43,886 of 2,306,281) and 1.20% (20,119 of 1,669,927) — **but a
unit percentage is the wrong measure for this change, and the first cut of this entry misapplied it.** It adds an
`incomplete[Db]` marker, not `Unknown`, so it is priced by whether its charges are genuine and by the gate
flips it causes, not by reach. **Gate flips: 0.** Every one of the 43,867 / 20,111 newly marked rows had an
EMPTY `tables` surface on v0.39.2, and `allow Db` already refuses an empty surface (`Policy.checkAllowlist`,
AS-EFF-008 "performs Db with no visible literal"), so those rows exit 1 under `allow Db … <v>` on both
releases; `deny Db` is 1 on both; `deny Unknown` does not read `incomplete`. The only rows whose answer can
move are `Db ∧ tables ∧ ¬incomplete` — 2 on the 372-jar corpus, 3 on the census — and none did. 92% of the
marks (40,320) are transitive propagation from 3,547 own-call sites in 27 non-SQL database-client jars
(orientdb, redisson, lettuce, spring-data-redis, jedis, spring-data-mongodb, spanner…) — the key- and
collection-taking owners R794 named. The one change in this tree that DOES flip a user-visible gate through
`Db` is the Neo4j classifier addition in the R794-regression entry below (from `ae2d903`): +372 rows gain a concrete `Db`, so `deny Db`/`pure` go 0 → 1 on them.

**The costs, named.** The floor brings back v0.39.2's over-marks:
- `new SQLException(msg)`;
- `rs.getString(col)`;
- a handle put in a container and never run;
- `createArrayOf → setArray → execute(literal)`;
- a handle only printed or configured.

Eight `test/smoke.sh` controls that R794/R824/R825 pinned at 0 are 1 again and say why. R825's named silence
`z1MapIface` (R833) is 1. **R834's field half is closed by the floor:** the library's storing function carries
the mark in its own report, and a chained consumer inherits it. The general "this returns or stores a runtime
handle" publication is contract work and is not attempted.


### SOUNDNESS R825: the frames that EXECUTE a runtime-loaded query handle are marked (`DbHandleFlow`), and the partial-literal hole is closed

**This entry was rewritten by R840 above, because as first written it was false.** It claimed the pass failed
closed ("every rule that does not mark is a stated carve-out … forgetting one over-marks"). It claimed the mark
lands on the frame whose extent runs the handle. It claimed its controls stayed 0. It called its disclosures
fail-closed escapes. And it named `z1MapIface` as a pre-existing residual rather than a regression. A
re-review disproved all five.

**What it did find is real.** At 5f695f9 the builder rule from R794b, R819 and R824 marked only when a trace
from the load to the terminal succeeded. A release review EXECUTED 17 shapes on H2, and ten more were found and
executed the same way. Each read `secrets` beside a benign `users` literal and exited 1 on v0.39.2, 0 at
5f695f9. Examples:
- `Objects.requireNonNull(prep(c,sql)).executeBatch()`
- `Optional.ofNullable(mk(em,sql)).orElseThrow()…`
- `List.of(mk2(em,sql)).get(0)…`
- a lambda capture, and `q::getResultList`
- a record component
- an anonymous class
- `CompletableFuture.supplyAsync`
- Kotlin `listOf(…).first()`, `Pair` and `map { }`

**In the tree that ships, every one of them is disclosed by the restored 0.39.2 floor (R840).** `DbHandleFlow`
adds what 0.39.2 never marked: the frame that EXECUTES a handle loaded elsewhere. That includes a field read
(`s1Run`, `e4Run`, `a1Run`), a helper's return, a callee handed the handle, and a stream of loader references
(`l4U`). It marks only a seen execution.

**Two engine changes it made, both kept.** (1) A `ResultSet` and its kin are the product of an execution, not
a handle. Tracked as handles, one Hikari proxy hedged 31,762 hazelcast rows through CHA. (2) A per-call `Db`
rule hole: a literal anywhere in the argument window counted as a captured locator even when another `String`
argument was runtime, so `md.getColumns(null, null, table, "%")` left the caller-chosen table unmarked.

### ⚠ SOUNDNESS R824 FIXED — a query handle round-tripped through a JDK container and then executed

The R819 forward walk followed a value only into the RESULT of the call that consumed it — for `List.add`
a boolean, for `Map.put` the previous value — so the container itself was never tainted:
`m.put(k, q); m.get(k).getResultList()`, `l.add(q); l.get(0)…`, and a `Map<String,Query>` field `put` in one
method and executed in another each exited **0** at 49d61cd and at ae2d903, and **1** on v0.39.2 and at the
pre-R794 commit. EXECUTED on H2 through jOOQ: `mapU` returned `hunter2`, `listU` `api`, `bothU` `hunter2`.

**The fix: a container ABSORBS the handle handed into it.** An argument that is tracked taints the call's
receiver (`put`, `add`, `push`, `set`, an array store), and a read back out of it (`get`, `pop`, an iterator,
an array load) is the handle again. Fields are covered by the same index R819 built — a field that is itself
a container of runtime-loaded handles (`cache.put(k, em.createNativeQuery(sql))`, `slots[0] = …`) marks a
terminal on anything read out of it. The same review found one more container-like shape v0.39.2 caught and
49d61cd missed, closed here by the same mechanism: a handle PRODUCED by a project lambda handed to the call
(`m.computeIfAbsent(sql, k -> em.createNativeQuery(k)).getResultList()`).

**The direction that must not move, pinned** (R840: no longer, because the restored 0.39.2 floor marks `createArrayOf` and the never-run container again; smoke now expects 1 for both): a receiver that is itself SQL-bearing — a statement, a session,
an entity manager — does NOT absorb, so `ps.setArray(1, conn.createArrayOf(type, xs)); ps.execute()` beside a
literal query still certifies (the R794 partition's over-follow), and a Hibernate session handed a query does
not hedge its unrelated `getTransaction().rollback()`. A handle put in a container and never executed stays
unmarked. Walk STARTS now exclude builders returning query text or a bound value (`String`, `Object`, boxed
and `java.sql` value types); without that, `vals.add(rs.getObject(col)); jdbc.update("… ?", vals.toArray())`
would charge a bound value as an unseen query. A first cut of the field index also treated a `String`
operand as a stored handle (`delegate.addBatch(sql)` found itself as its own loader) and hedged every
JDBC/JPA wrapper's `delegate` field — 2,312 rows in `jakarta.faces`' `ResultSetDataModel` alone; the A/B
caught it, and only handle-typed operands count now.

**A/B, 49d61cd → this build:** 372 jars, **+1** `incomplete[Db]` row; 452 jars, **0**. Nothing loses a
marker, 0 gate flips either way, 0 classes skipped as unanalyzable in any arm. The one new row is an
over-mark of another row's class, named: liquibase `ExecutablePreparedStatementBase.getCachedStatement`,
whose statement cache really holds runtime SQL but whose terminal is `PreparedStatement.getConnection()` —
the classifier charges that `Db` (SOUNDNESS R821's class). 6 new mark sites in all (mybatis
`BatchExecutor.statementList`, a `List<Statement>` executed with `executeBatch`, is the textbook case), and
50 sites that stopped marking through the walk — all String/Object starts on rows the Db call's own rule
still marks.

**Superseded by R825 above — this entry closed the shapes its fixtures name, not the container class.** A handle
built by a helper and put in a container (`List.of(mk2(em, sql)).get(0)`), a same-frame `addBatch` into a list,
and a `static final` map filled through a helper all stayed silent at this commit and were executed on H2.

**The R819 entry's parity price was of the wrong thing.** Its "hand-off to unseen code" option started from
String and Object returns as well as handles, and would have closed this defect only by also marking a
handle put in a list and never run. The real price of closing it is the one row above.

Fixtures (`test/smoke.sh`, 10 assertions): 7 fail on 49d61cd; on v0.39.2 `cacheExecU`/`slotExecU` fail
(silent there too — now better than 0.39.2) and the two controls fail (0.39.2 marked the never-executed
container and the bound `createArrayOf`).

### ⚠ SOUNDNESS R819 FIXED — a query handle that reaches its terminal as a PARAMETER or through a FIELD

The R794-builder fix below walks back from the terminal, so it could not see a handle that ARRIVES there:
`runQ(em.createNativeQuery(sql))` with `runQ(q) { return q.getResultList(); }`, a handle stored in a field and
executed later, a static field, a container hop (`List.of(q).get(0).getResultList()`) or an interface
implementation. Each exited **0** under `allow Db in <m> users` beside a benign literal, where the v0.39.2 jar
exited 1. EXECUTED on H2 through jOOQ: `argC(c, d, "SELECT v FROM secrets")` returned `hunter2` and
`initExec(…, "SELECT k FROM secrets")` returned `api`, both at exit 0 before this change.

**Two mechanisms, both keyed on a Db call that really runs.** (1) A builder that takes a runtime `String` is
followed FORWARD — through copies, through the result of any call that consumes it, and (depth-bounded, CHA
over project subtypes) into the matching parameter of every project body it is handed to — and its function is
marked only if that walk reaches a Db call. (2) A field that some project method stores a runtime-loaded query
handle into is recorded, and a terminal invoked on a read of that field is marked wherever it runs. The field
index counts only loaders on a SQL-bearing owner or ones the classifier charges `Db`, and never a Connection/
DataSource acquisition — without that narrowing a `TransactionManager` field wired by component name hedged
11,223 infinispan rows, and liquibase's runtime-URL connection field flipped a correct `tables: [iiviews]` row.

**Versus v0.39.2, shape by shape** (fixtures in `test/smoke.sh`; `rel` = the v0.39.2 jar):
handle to a project helper, through an interface, in a field executed in the same frame, in a static field, via
a container, stored then executed by a callee — `rel` 1, now 1. A field executed by ANOTHER method than the one
that loaded it — `rel` **0**, now 1 (better than 0.39.2). **Still weaker than 0.39.2, SILENT — and this list was NOT exhaustive (R825 above executed 17 more):**
a handle handed to code this scan has no body for (`f.apply(em.createNativeQuery(sql))` with an opaque
`Function`); and a function that only LOADS a handle it never executes (`store` into a field, `addTo(st, sql)`
into a caller's statement) — `rel` 1, now 0 on that function, while the function that executes it is marked.

**Parity was measured and not bought.** Also marking a handle handed to unseen code costs, over 372 / 452
corpus jars, +519 / +52 hedged rows carrying `Db`, +2,176 / +1,847 rows carrying NO `Db` and +173 / +127 rows
that exist only for the hedge, led by `StringBuilder.append`, `Map.put`, `List.add`, `Class.isInstance`. Full
fixture parity (also marking pure loaders) costs +2,924 / +114, +2,844 / +3,451 and +269 / +284, led by
`appendSql`, loggers and `StringHelper`. None of those marks is a query executor.

**A/B, R794-builder fix → this build:** 372 jars, +2 `incomplete[Db]` rows (hazelcast `WriteJdbcP`, whose
statement field holds the user-supplied sink SQL); 452 jars, +15 (pgjdbc-benchmark `InsertBatch`, a statement
field prepared from a built SQL string, and its generated JMH stubs). Every one audited as a real runtime-SQL
execution; 0 rows lose anything; 0 gate flips in either direction on either corpus (2 and 5 certifiable
rows — R798's caveat, the flip count is not evidence). One engine defect caught on the way by the A/B rather
than by any test: the field index recursed into itself, overflowed the stack and made the scanner SKIP whole
classes as unanalyzable, dropping their effects (88,242 rows lost `Db` in that run). It is guarded; the final
arms were checked for zero `unanalyzable` classes, which a green suite does not show.

### ⚠ SOUNDNESS R794 REGRESSION FIXED — a query BUILDER loads the SQL one call before the terminal runs it

**The R794 entry below shipped a silent under-report, and this entry is its correction.** R794 keyed the `Db`
mark on `effect == DB` and — through `dbCallCouldNameALocator` — declined every zero-argument `Db` call. The
builder idiom lives exactly in that gap: the call that takes the SQL is a builder the classifier deliberately
leaves pure, and the call that runs it takes no argument. Before R794 the old owner-list guard had marked the
builder by accident; after it, nothing marked either call, so a benign sibling literal certified caller-chosen
SQL. EXECUTED against H2: `batch_c(c, st, "UPDATE secrets …")` really rewrote `secrets` and jOOQ's
`resultQuery(sql).fetch()` really read it, while `allow Db in <fn> users` exited **0** on the unit AND its
caller. Reproduced at the R794 commit on ten spellings — JPA `em.createNativeQuery(sql).getResultList()` and
`createQuery`, Hibernate `session.createNativeQuery(sql).list()` / `createQuery(hql, T).list()`, jOOQ
`resultQuery(sql).fetch()` and `query(sql).execute()`, R2DBC `createStatement(sql).execute()`, JDBC
`addBatch(sql); executeBatch()`, and a helper `Query q(String s) { return em.createNativeQuery(s); }` —
every one exit 1 on the pre-R794 jar and exit 0 at R794. **R794's own named case was never closed either:**
`MongoDatabase.getCollection(param).drop()` is the same zero-argument shape and exited 0 at the R794 commit.

**The rule is keyed on the effect at the TERMINAL, not on a builder table.** A `Db` call that names no locator
of its own is only as visible as the calls that loaded its receiver: the mark walks the receiver back through
the builder chain (`createNativeQuery(sql).setParameter(1, v).getResultList()`), the void loaders on the same
object (`st.addBatch(sql)`, or a helper handed the statement and the string), and — depth-bounded — the body of
a project method that returned the handle (`em.createNativeQuery(this.sql)` in a helper), and marks if any of
them took a runtime `String`. The alternative — mark every builder whose handle leaves its frame — was built and
measured first: 5,785 marks over 372 jars, led by loggers, `appendSql`, `Identifier.toIdentifier` and jOOQ's own
DSL internals, i.e. R794's fabrication class again. **Which way it fails, SILENT — the named cases below, and (R825) every other hop the walk did not model:** a handle that
arrives as a PARAMETER or FIELD (`void run(Query q) { q.getResultList(); }` called as
`run(em.createNativeQuery(sql))` — exit 0 at this entry's commit and regressed against 0.39.2; **closed by the
R819 entry above**); a helper reached by virtual dispatch or living in a chained dependency; a non-`String`
locator; a LITERAL locator on a non-SQL builder (`mongo.getCollection("secrets").drop()`, which no `tables`
surface captures).

**Three classifier misses of the same shape, found by the fixture and the partition:** javac names a call's
receiver by its STATIC type, so `org.hibernate.query.NativeQuery.list` (Hibernate 5.2+/6, and `SQLQuery`
before it), jOOQ's `RowCountQuery.execute` (what `DSLContext.query(String)` returns since 3.14) and Neo4j's
`QueryRunner.run` (Spring Data Neo4j runs its Cypher through it) matched no rule — `deny Db` exited **0** over
all three, on both the pre-R794 jar and R794. Each now charges `Db`, and each new charge was ground-truthed:
372 rows gain `Db`, all in `neo4j-java-driver` / `spring-data-neo4j`, reaching 17 methods whose bodies run a
Cypher query.

**A/B, two corpora, R794 → this build.** 372 jars (2,306,281 analysed units): 416 rows gain `incomplete[Db]`,
0 lose it, 372 rows gain `Db` in `inferred` (above), 0 lose it. 452 jars (1,669,927 units): 16 gain
`incomplete[Db]`, nothing else moves. Of the 416, 13 are over-marks, named rather than hidden: liquibase's
`ps.getConnection()` beside a `SqlTypeValue.setTypeValue(ps, …, typeName)` (6), and quartz's JNDI
`lookup(url).getConnection()`, where the runtime string names the database, not a table (7). **Gate flips: 0 in
either direction on either corpus — and that is not evidence of safety**: only 2 (372) and 5 (452) rows are
certifiable under `allow Db` at all, because java is heavily hedged on `Db` (see R794's entry). What licenses
the change is the executed fixtures and their gate flips (`test/smoke.sh`: 14 of 18 new assertions fail on the
R794 jar, the 4 that pass are over-charge controls).

**The 36,169 rows R794 moved and nobody audited.** R794's evidence partitioned only the 13,523 lost markers on
rows WITHOUT `Db`. The rest — **36,169 rows that carry `Db` and lost `incomplete[Db]`** (not ~32,000: that figure
subtracted the 3,913 vanished rows twice) — are partitioned here by an instrument independent of the fix: a
forward walk from each pre-R794 mark site in reach of the row, calibrated first on 5 seeded rows (a seeded
real loss the fix misses must land in the real-loss bucket, and did). On the 35,833 rows keyed by name:
32,087 DETERMINED (every origin value dies, or leaves as a `String`/primitive/exception whose consumer is
itself guarded, or the jar has no other kind of origin); 19 RESTORED by this fix; 899 whose origin is an
object that leaves its frame and 2,789 whose origin the call-graph sidecar could not attribute — both
hand-audited BY ORIGIN SHAPE (jdbi binders, lexer and mapper internals, `java.sql` value types such as
`Timestamp`/`Array`/`Struct`, Spring's `SQLErrorCodes`: none a query handle; one real shape, Neo4j
`QueryRunner.run`, fixed above); 39 flagged by the instrument as real losses — two shapes, both a bound VALUE
(`createArrayOf`, `AbstractSqlTypeValue.createTypeValue`) that the instrument over-followed into
`ps.getConnection()`. So the unaudited half was, as far as this instrument reaches, overwhelmingly R794's
fabrications going away — the regression lived in shapes the corpus barely contains, which is why the corpus
A/B could not have found it.

### ⚠ SOUNDNESS R799 FIXED — a runtime path VALUE is hedged by where it goes, not by being built

`Path.of(p)`, `Paths.get(p)` and `new File(p)` touch no disk, but the runtime-path branch marked
`incomplete: ["Fs"]` at them unconditionally, so `Path.of(p).getFileName().startsWith("x")` beside a
benign write made a correct `allow Fs in <m> /tmp/benign` exit 1. The mark is now dropped only when the
path is INDETERMINATE (so R409 marks any Fs use of it) AND every use of the value in that frame is either a
`Path`/`File` operand of a call the classifier charges `Fs` or path algebra ending in a primitive.
Anything else keeps the mark: a return, a field/array store, a `String` conversion, an argument to any
other call, composition into `new File(v, child)`, a `super(path)` in a `File` subclass, or a
determined path that the capture did not record.

**Not R794's remedy, and the difference is measured.** Keying the mark on `effect == Fs` alone went silent
on five EXECUTED arms where the value reaches a sink the classifier does not charge `Fs`
(`Font.createFont(int, File)`, `FileImageOutputStream(File)`, `StreamResult(File)`,
`DocumentBuilder.parse(File)`, `ProcessBuilder.redirectOutput(File)`). Three more silences appeared in
intermediate cuts and each is pinned in smoke: composition into a new `File` (tomcat
`DiskFileItem.getTempFile`), a `File` subclass's `delete()` (derby `DirFile`, which R409 cannot read), and
`String s = "/etc/hosts"; Files.readAllBytes(Paths.get(s))` beside a benign literal (exit 0 over a real
read — provenance calls it determined, the capture never recorded it).

A/B — `bin/corpus-ab.py`, 452-jar census, 1,215,656 → 1,215,650 rows: ADDED 0, REMOVED 6, CHANGED 10,
`incomplete` the only field that moves, and none of the 16 rows carries `Fs` in `inferred`. The row's
"1,415 rows with no Fs" is mostly NOT recoverable: of 1,831 sites the old rule marked, 578 are proven
harmless, and the rest hand the value on — often to code that really does Fs (ant `FileUtils.copyFile`,
POI, PDFBox).

**What stays OPEN in `Fs`, so nobody reads this entry as the surface being closed:** SOUNDNESS R812 (a
two-argument `new File(parent, child)` with a RUNTIME child is never masked, so a benign literal beside it
certifies a caller-chosen path), R813 (`File` subclasses, whose `delete()`/`exists()` arrive on
an owner the receiver test does not read — pinned here for derby's `DirFile`, open in general) and R814 (~150
JDK `File`/`Path` sinks the classifier does not charge `Fs` at all; the five executed above are examples, not
the list). For those, the runtime-path mark this entry keeps is the only disclosure.

### ⚠ SOUNDNESS R794 + R795 FIXED — every masking guard is now keyed on the EFFECT, and no owner table is left to fall behind the classifier

**Amended by R840 (top of this section).** The owner-list guard this entry removed is BACK, as a floor beside
the effect-keyed mark. So the "LOST" rows in the table below, including the 17,436 no-`Db` hedges, are
published again by the tree that ships. What this entry ADDS still stands: the effect-keyed mark on every
`Db` owner, and the Net rule.

**⚠ READ THE ENTRY ABOVE FIRST: this change introduced a silent under-report.** Keying the mark on the effect
and exempting zero-argument calls dropped every query BUILDER (`em.createNativeQuery(sql).getResultList()`,
`st.addBatch(sql); st.executeBatch()`, jOOQ, Hibernate, R2DBC) — the old guard had marked them by accident — and
never closed the `MongoDatabase.getCollection(param).drop()` shape this entry names below. The "Mongo drivers"
claim in the next paragraph was true only for calls that carry the key as an argument.

**R794 — the `Db` masking guard was the last one keyed on an owner INCLUSION list.** `surfaceIncomplete.add("Db")`
fired only inside `isSqlBearingOwner`, which names 13 of the 65 owner families `Classifier.classify` charges
`Db`. Everything outside it — all of Redis (Jedis, JedisCluster, Redisson, `RedisTemplate`, Lettuce), both
Mongo drivers, Couchbase, Elasticsearch, Cassandra, Exposed, Liquibase, `groovy.sql.Sql` — reached **no
guard at all**, so a benign sibling SQL literal certified them. MEASURED against real Jedis 5.1.3 and a
local RESP listener, which logged `GET session:victim:token` — the caller's key really left the process —
while `allow Db in <fn> users` exited **0** on the unit AND on its caller. The mark now keys on
`effect == Effect.DB`; the table CAPTURE stays owner-gated, because widening a capture fabricates a
destination while widening a mark only discloses.

**R795 — the `Net` guard asked "did this call take an argument" when the question is "did this call reach a
destination I cannot see".** `carriesArgs = !desc.startsWith("()")` declined every zero-argument call, so
`c.getInputStream()` / `connect()` / `getResponseCode()` on a caller-supplied `URLConnection` marked
nothing — while `c.getHeaderField("X")`, which opens no connection, DID. MEASURED against a real local HTTP
server, which served `GET /exfil-path`, at gate exit **0** on the unit and its caller. The rule now reads the
RECEIVER, exactly as R477 did for `ProcessBuilder` — and it is keyed on `isHostBearingOwner`, the list the
host-CAPTURE rule already uses, rather than a second table of connection owners. That wider keying closed a
second live bypass the row did not name: `f(Socket s) { s.getOutputStream().write(secret); }` beside a benign
`new Socket(…)` literal, ground-truthed against a listener that really received the bytes.

**A/B — `bin/corpus-ab.py`, 372 jars, 2,306,281 analysed units, 1,501,297 → 1,497,384 rows.** `inferred` is
unmoved; `incomplete` is the only field that differs on any row.

| | rows | % of analysed units |
|---|---|---|
| GAINED `incomplete[Db]` (every one on a row that carries `Db`) | 43,834 | 1.90% |
| GAINED `incomplete[Net]` (every one on a row that carries `Net`) | 4,887 | 0.21% |
| LOST `incomplete[Db]` — a hedge the old guard fabricated | 49,692 | 2.15% |
| …of which the row carried no `Db` effect at all | 13,523 | 0.59% |
| rows that vanished entirely (their only content was that fabricated hedge) | 3,913 | 0.17% |
| **gate flips** (a row that was certifiable and no longer is) | **5** | 0.0002% |

**It is not a disclosure-ONLY change, and the removals are the larger half.** The old `Db` block was never
gated on the effect, so it marked any call on a `java.sql.*` / `org.hibernate.*` / `org.jooq.*` owner that
carried a `String` — including `new SQLException(msg)`. **17,436 rows carried `incomplete: ["Db"]` while
performing no `Db` at all; the new guard publishes none of them.** Executed control: those rows' gate exits
are identical on both arms (a function with no `Db` cannot be gated by `allow Db`), and the one shape whose
verdict does move — a method reaching only `users` that also constructs a `SQLException` — goes from a FALSE
failure (exit 1) to a pass.

**Gate flips are 5 in 372 jars because only 78 rows in 2.3M analysed units were certifiable to begin with**
(2 `Db`, 76 `Net`) — java is heavily hedged on both surfaces: 97% on `Net` (345,175 of 355,230 rows) and
71% on `Db` (141,819 of 199,193 rows) carried `incomplete` before this change. (This sentence said "~97% on both
surfaces" until the next release's review; the `Db` figure was always 71%.) That number is a statement about the
corpus, not a safety claim: the shape that flips is by construction a function holding BOTH a captured
literal and an invisible locator, i.e. the masking shape itself. The user-visible cost, stated as a shape:
a method that reads a declared SQL table AND touches a cache candor publishes no key surface for can no
longer be certified by `allow Db` — even when the cache key is a literal, because candor models no Redis/
Mongo key surface for a policy to be checked against. A pure-JDBC method is unaffected.

**The one over-mask this found and fixed before shipping:** a Spring-Data repository call carries its
locator on the ENTITY (`@Table(name="users")`), not in its own argument window, so the derived guard
withdrew a `tables: ["users"]` surface the engine had correctly derived. `repoCallSynthesizesDb` is now ONE
predicate consulted by both the synthesis and the guard — smoke's JPA arm caught it on the first run.

`test/smoke.sh` gains 16 assertions for the two rows, calibrated by replaying their exact fixtures against
the pre-fix jar: **8 fail on it** (3 of R794's 6, 5 of R795's 10 — every `incomplete` pin and every masked
gate exit, on the unit and on its caller). The 8 that pass are the over-charge controls, whose job is the
other direction: they fail if the FIX over-masks, which is what caught the JPA declarative-table regression
below on the first run.

### SOUNDNESS R218 FIXED — one fact was spelled two ways in one report, and R626's silent probe now has a gate

**R218 — `handleInvokeDynamic`'s project-owner branch spelled its `dispatch:` owner with SLASHES.** It built
the detail from `h.getOwner()`, an ASM INTERNAL name, while the other eight `DISPATCH` producers — all
reached through `handleMethodInsn`, whose `owner` local is `min.owner.replace('/', '.')` — spell the same
fact dotted. So a consumer grouping or matching on `unknownWhy` saw two reasons where there is one, which
is the whole purpose of the key (§F1 q7: a key two paths spell differently). The `samCha` producer one
branch over already dotted its owner and its comment named the neighbour as *"a separate, pre-existing
defect"*; both sites now dot, and that comment is corrected rather than left to go stale.

**PRE, measured on the 452-jar census: 105 slashed details across 18 jars** — and on three of them the very
same owner+member appeared under BOTH spellings in one report (`redis/clients/jedis/Builder.build` beside
`redis.clients.jedis.Builder.build` in jedis-5.1.3 and 6.0.0, `reactor/core/CoreSubscriber.currentContext`
in reactor-core 3.6.7 and 3.8.0-M3, and four owners at once in ant-1.10.14). **POST: 0 slashed details in
452 jars.**

**A/B — `bin/corpus-ab.py`, 452 jars, 1,220,848 rows, arms `0dd64ea4` (pre jar) vs `d23ac8bd` (post jar):
ADDED 0 / REMOVED 0 / CHANGED 99** (0.0081%), `inferred`-only key **0 changed**. All 99 audited in full:
`unknownWhy` is the only field that differs on any of them — **84 pure re-spellings and 15 rows whose
pre-image carried BOTH spellings and whose post-image carries one**, which is the defect collapsing rather
than anything being lost. 20 distinct details re-spelled, across 18 of 452 entries.
**Gate parity: 108 pairs (6 policy forms x the 18 touched jars), 0 exit-code and 0 violation-count
differences** — expected, because the reason KIND is `DISPATCH` on both sides and `Policy.reasonClassesOf`
reads the kind, never the detail. (That sweep is non-vacuous: on jedis-5.1.3 the same instrument reads
4,061 / 3,062 / 0 violations for `deny Unknown` / `deny Net` / `deny Clipboard`.)

`DispatchReasonSpellingTest` lands with it and is calibrated by REVERT, not by reasoning: with the two
lines put back, two of its three tests go red with
`one report, one spelling. Got app/Sam.size among [app/Sam.size, java.io.DataInputStream.read, java.io.FilterInputStream.read]`
— the defect reproduced inside the test's own fixture. **And the fixture had to be proven to reach the
code first:** a `return Sam::size;` spelling produced ZERO `dispatch:` reasons, because a reference that
ESCAPES UNINVOKED is deliberately skipped by that branch; handing it to `mapToInt` is what runs it.
`twelveImplementorsIsTheControlThatKeepsThisArmHonest` pins the other side of `CHA_FANOUT_LIMIT` so a
future silencing of the arm cannot leave the main test green for the wrong reason.

**R626 — the owner-blanket denylist probe is a SILENT instrument, and now it has a gate.**
`isOwnerBlanketRule` asks the classifier *"would your rule fire for a method name that cannot exist?"*, and
a TRUE answer denylists the owner from R131's supertype walk. `Classifier.classify` consults
`isPureHandleAccessor` FIRST, so the first carve-out written in a NEGATED or predicate shape
(`!method.startsWith("read")`, `!isEffectfulVerb(method)`) swallows the probe, the denylist switches **off
for exactly the owners that have carve-outs**, and R131's walk starts fabricating — with nothing going red.
`OwnerBlanketProbeGateTest` pins both of the row's directions over the 15 owners that carry both a blanket
rule and a carve-out, plus the residual the original commit did not state (a DESCRIPTOR-ONLY rule reads as
blanket to the probe, so R131 is inert over that rule family — pinned in both directions on
`org.redisson.config.Config`). Calibrated by injection TWICE, in two unrelated arms, because a gate that
fires only for the arm its author was looking at is the §9 failure:

```
java.net.Socket: isPureHandleAccessor answered TRUE for a NUL-bracketed non-identifier … ==> expected: <false> but was: <true>
java.net.Socket has a blanket rule AND an isPureHandleAccessor carve-out …              ==> expected: <true>  but was: <false>
java.io.File:    isPureHandleAccessor answered TRUE for a NUL-bracketed non-identifier … ==> expected: <false> but was: <true>
```

`BLANKET_PROBE` becomes package-private so the test pins the ONE definition rather than a copy of the
string (§G). No behaviour change from that, and none intended: green is 1,119 gradle tests + 601 smoke
assertions, 0 failures.


### ⚠ SOUNDNESS R716 + R717 FIXED — the last two `Unknown` charges in the engine that named no hole at all

**READ THE TABLE THE OTHER WAY UP: the finding is `[reflect]` 1 → 34, not `[dispatch,unresolved]` 34 → 22.** A user who wrote exactly the class the spec assigns to `Class.forName` was silently missing 33 units on commons-cli. The 12 that leave `[dispatch,unresolved]` are that same fix seen from the other side — and **the direct spelling `Class.forName(s)` has projected to `reflect` since 0.19, so it was ALREADY outside those forms. The reference spelling was inside them only for want of a label**, and only in units with no other `Unknown` reach, because the `{unresolved}` floor fires only on an EMPTY class set. Coverage that depends on how a dependency spells a call, and disappears the moment any tagged neighbour is present, is not coverage anyone could rely on.

Two sites charged `Unknown` with **`unknownWhy` absent**, and a token that is absent contributes NOTHING to
the §6.2 reason class: `Policy.reasonClassesOf` floors at `{unresolved}` only on an **empty** token set, so a
reasonless charge was visible to `deny Unknown[unresolved]` exactly while it was the unit's ONLY `Unknown`
and invisible to every scoped form the moment a tagged one stood beside it.

- **R716 — a method REFERENCE to a classifier-`Unknown` non-project target.** `Converter.CLASS = Class::forName`
  reported `inferred:['Unknown']` with `unknownWhy` and `calls` both absent, while the direct call
  `Class.forName(s)` in the same class reported `reflect:java.lang.Class.forName`. One variable, the spelling.
  It also **corrects R622's census**, which enumerated 21 `dir.add(Effect.UNKNOWN)` sites and called R131's
  walk the only reasonless one: this is the 22nd, invisible to that grep because it adds a *variable*
  (`dir.add(eff)`).
- **R717 — the project-owner supertype walk unions into `dir` but keeps ONE `effect`.** Two modelled
  supertypes disagreeing, with `Unknown` not last in HashSet order, published `Unknown` while
  `effectMetadata` — the only route that names one — was handed the other effect.

Both take the kind from `Classifier.unknownKind`, the same authority the direct call uses. **No effect moves:
`inferred` is byte-identical across the 452-jar census** (`ADDED 0 / REMOVED 0`, `inferred`-keyed diff
`0/0/0`), and bare `deny Unknown` / `deny Unknown[dynamic]` are unchanged on every jar measured. What moves
is which NARROWED form bites.

**IF YOU WROTE `deny Unknown[unresolved]` OR `deny Unknown[dispatch,unresolved]`, RE-READ IT.** A hole that
acquires a correct class is no longer *unclassifiable*, so it leaves the `unresolved` floor. On the one census
jar that reaches R716 — **commons-cli 1.8.0**, `Converter.<clinit>` — 33 units gain `reflect` transitively:

    deny Unknown                      72 ->  72   (unchanged)
    deny Unknown[dynamic]             72 ->  72   (unchanged)
    deny Unknown[reflect]              1 ->  34   GAINS 33
    deny Unknown[reflect,unresolved]  13 ->  34   GAINS 21
    deny Unknown[dispatch,unresolved] 34 ->  22   LOSES 12
    deny Unknown[unresolved] ALONE    12 ->   0   exit 1 -> 0  ← a real FAIL->PASS

The 25 highest-reach census jars are **byte-identical on all six forms** (300 runs, 0 errors), and R717's
reach over all 452 jars is **zero** — its fix is demonstrated by fixture, not by corpus, and is written down
as safety-only rather than presented as a measured win.

### ⚠ SOUNDNESS R675 FIXED (filed as R712) — a classifier `Unknown` carries the reason CLASS ITS OWN RULE licenses, not a constant `reflect:`, and R622's withheld label lands with it

`effectMetadata` tagged **every** `Unknown` the κ classifier returns — all 38 rules — with the constant
`Kind.REFLECT`. §6.2's reason CLASS is the closed vocabulary `deny E Unknown[class…]` quantifies over, so
that constant was not cosmetic:

- the **java.io filter/buffered delegation** was filed `reflect:` while the rule's own comment calls it a
  delegation *"to a wrapped stream of unknown concrete type … which candor cannot resolve"* — a
  **dispatch**, and the single biggest `Unknown` family this engine has;
- **`com.sun.jna.Function.invoke`**, **`java.lang.foreign.SymbolLookup.find`/`Linker.upcallStub`**, both
  `Unsafe` spellings and **`ai.onnxruntime.OrtSession.run`** were filed `reflect:` and are **native**.

**IF YOU WROTE `deny Unknown[reflect]` TO CATCH JNA, `Unsafe`, Panama OR ONNX, WRITE
`deny Unknown[reflect,native]`.** Those 590 tokens are now `native:`, so `[reflect]` alone stops seeing
them — and that is one FAIL→PASS a reader of this entry could hit without knowing why. **A second:** a scoped
`deny Unknown[reflect] <fn>` over a `java.io` delegation (`FilterInputStream.read()`) also goes FAIL → PASS,
because that dispatch is now `dispatch:` — measured by the v0.39.3 re-review; bare `deny Unknown` is unchanged. The label was
wrong before and the policy was relying on the mislabel, but nobody relying on it can tell that from the
table above, which is why it is spelled out here rather than left to be inferred. `deny Unknown` and
`deny Unknown[dynamic]` are byte-identical across this change; `[dispatch,unresolved]` GAINS 895.

Six of the 38 rules move; 32 are genuinely reflection or metaprogramming and do not. The kind now comes
from `Classifier.unknownKind`, a per-rule table keyed on the rule's OWNER (every one of the 38 rules is
owner-keyed and no owner appears in two of them, and the table is consulted only once `classify` has
answered `UNKNOWN`, so the method/descriptor dimension cannot change the answer). The derivation is
written down rule by rule, with its two near-misses, in `UnknownReasonKindTableTest`.

**R622 lands in the same change, which is the only way it lands.** `ef7b210` shipped R623 + R624 and
WITHHELD the R131 supertype walk's `Unknown` label (`if (se != Effect.UNKNOWN) effectMetadata(…)`) because
the label it would have got was the wrong one. R675 alone would have moved the SUPERTYPE spelling only,
leaving `deny Unknown[dispatch]` firing on `FilterInputStream.read` and not on `DataInputStream.read` — the
second-spelling defect with the classes swapped. The guard is gone and the walk's kind is read off the
CHARGING SUPERTYPE's rule, so both spellings land in one class; `SupertypeWalkGuardRoutingTest`'s two
`@Disabled` R622 tests are live again, unedited.

**THIS IS A RELABEL, SO IT MOVES GATES BOTH WAYS.** Six policy forms × the 25 highest-reach census jars ×
2 arms, 300 runs, 0 errors:

| policy | pre | post | exit transitions |
|---|---|---|---|
| `deny Unknown` | 158,243 | 158,243 | none |
| `deny Unknown[dynamic]` | 158,243 | 158,243 | none |
| `deny Unknown[dispatch,unresolved]` | 146,375 | **147,270** | none (19 jars gain) |
| `deny Unknown[reflect]` | 134,831 | **130,926** | none (20 jars lose) |
| `deny Unknown[reflect,unresolved]` | 135,749 | **130,926** | **1 jar 1 → 0** (fontbox 28 → 0) |
| `deny Unknown[unresolved]` ALONE | 918 | **0** | **20 jars 1 → 0**, 2 jars 1 → 2 |

`deny Unknown` and `Unknown[dynamic]` — every class — are byte-identical: nothing goes silent, no unit
loses its `Unknown`, and no effect set moves. What changes is WHICH narrowed form bites. `[unresolved]`
named alone relaxes to zero, and that is what a hole acquiring a correct class MEANS: holes that were
unclassifiable are now classified, and `[dispatch,unresolved]` gains 895 violations. **Those two figures
are NOT a reconciliation** — the 918 and the 895 are violation counts over the same 25 jars but over
different rule populations, and a violation propagates transitively while the A/B's 1,935 is a count of
DIRECT reason tokens on rows. What is checkable, and checked, is the DIRECTION of each form. The 2 jars going 1 → 2 (h2 ×2) are not a new refusal: their scans were already INCOMPLETE
(a nested archive candor did not read), and that verdict surfaces once the violation count reaches 0.

**A/B OVER THE 452-JAR CENSUS — `bin/corpus-ab.py`, `~/.candor/census/java` (`--check` COMPLETE), 452/452
compared, 1,220,848 rows per arm, key entry+package+fn+hash over a MULTISET, ALL fields.** Pre arm built
from `283d524`, jar sha1 prefixes 4081edf (pre) vs d453dbb (post), so the comparison could have failed.
Five predictions were written down before the run and all five held:

    ADDED 0    REMOVED 0    CHANGED 1,935   (0.1585% of post rows; 1,894 of them change the reason-CLASS
                                             SET, across 167 of 452 entries)
    inferred-only key: ADDED 0 REMOVED 0 CHANGED 0     — no effect set moves anywhere
    REACH: R674ROUTE 1,097 hits across 110 of 452 entries — IDENTICAL to R683's, so the walk runs exactly
           as often and what changed is the label inside it
    buckets: 1 (absent->concrete) 0 · 2 (absent->Unknown) 0 · 3 (concrete LOST) 0 · 4 (other) 1,935

**ALL 1,935 AUDITED BY MECHANISM — every token transition counted, none sampled — and `unknownWhy` is the
ONLY field that changed on any of them. ZERO tokens lost** (a `owner.member` detail present pre and absent
post: none), zero list-field losses of any kind. Matched on the detail, which does not move:

| transition | tokens | mechanism, ground-truthed from `javap` and not from candor's own report |
|---|---|---|
| `reflect:` → `dispatch:` | 960 | `BufferedReader.close` (220), `FilterInputStream.read` (69), `BufferedWriter.write` (68)… `javap` of `DataOutputStream.write(int)`: `getfield out:Ljava/io/OutputStream; invokevirtual java/io/OutputStream.write` — a dispatch on a caller-supplied field, no reflection in it |
| ABSENT → `dispatch:` | 697 | R622's withheld label landing: `DataOutputStream.write` (100), `PrintStream.flush` (84), `ZipInputStream.close`, `JarInputStream.close`, `PushbackInputStream.read`… |
| `reflect:` → `native:` | 590 | `jna.Function.invokeInt` (104), `Unsafe.getObject`/`putObject`/`getLong`/`copyMemory`… `javap`: `Function.invokeInt` → `com.sun.jna.Native.invokeInt`, declared **`static native int`** |
| ABSENT → `reflect:` | 7 | enumerated IN FULL: class-loader `defineClass`/`loadClass` reached through the walk from `java.lang.ClassLoader`'s rule (groovy ×2, tomcat ×2, h2 ×2, cxf). `javap`: `GroovyClassLoader.defineClass` → `invokespecial java/net/URLClassLoader.defineClass` |
| unchanged token beside a moved one | 165 | 128 `dispatch`, 32 `reflect`, 5 `callback` — the 41 rows whose class SET does not move |

**Consumer-visible beyond the gate, measured rather than predicted:** a `dispatch:OWNER.M` reason feeds
§3.1's unresolved-dispatch frontier, so `callers --include-unknown` discloses more. On commons-compress
`ZipArchiveInputStream.read`, `possibleViaUnknownDispatch` goes 75 → 106 while `direct` (63) and
`transitive` (350) are unchanged — the CONFIRMED sets are identical and only the disclosed lower bound
widens, which is what that field is for.

**AND THE AUDIT BOUNDARY WAS DRAWN AROUND R675's OWN TRIGGER — SOUNDNESS R714, found by grepping the
mechanism rather than the site.** `handleMethodInsn` runs TWO supertype re-classifications: R131's
EXTERNAL-owner walk (which every row in this vein is about) and, ten lines above it, the PROJECT-owner
walk, which assigns `effect` and so tags under the PROJECT class's own name — a name that matches no
classifier rule. Measured on a three-arm fixture before the fix existed: a project
`class MyStream extends FilterInputStream` calling the inherited `read()` reported
`reflect:app.T$MyStream.read` while both other spellings of that one syscall reported `dispatch:`. One
syscall, THREE spellings, two classes — R674's named trap one spelling further out. Its reach is not
marginal: closing it took `deny Unknown[reflect]` from −1,701 to −3,905 over the same 25 jars
(commons-compress 611 → 38, bcprov 2,590 → 1,028), i.e. 2,204 units in 25 jars would otherwise have kept
the wrong class.


**R713 FILED, NOT FOLDED IN.** Widening the boundary past R675's own trigger (`effectMetadata`) to *every*
consumer of a `Classifier.classify` `Unknown` found a FOURTH spelling: a method REFERENCE to a
classifier-`Unknown` non-project target (`Candor.java:6766-6767`) charges `Unknown` **with no reason at
all**, in both arms. Reproduced: `LongUnaryOperator op = u::getLong` handed to a sink reports
`inferred:['Unknown']` with `unknownWhy` ABSENT and `calls` ABSENT, while the direct `u.getLong(a)` reports
`native:sun.misc.Unsafe.getLong`. It is PRE-EXISTING and this change neither creates nor worsens it, and it
is a hole-NAMING change rather than a relabel — the distinction R675's own row was filed to keep
measurable — so it is a row, not a line in this diff. It also corrects R622's enumeration: that row said
R131's was "the ONLY reasonless `dir.add(Effect.UNKNOWN)` in the engine — all 21 sites enumerated", and
this is a 22nd, invisible to that census because it adds a VARIABLE (`dir.add(eff)`) rather than the
literal the grep looked for.

**Calibration (§1b), all four arms executed, not reasoned:**

- neuter `Classifier.unknownKind` to a bare `return REFLECT` → `UnknownReasonKindTableTest` 2/3 RED …
  **and every test in `SupertypeWalkGuardRoutingTest` stays GREEN.** Those tests assert PARITY, which is
  satisfiable by making all arms wrong, so they could never have caught R675 — which is why the kind table
  has its own test beside them.
- restore the `se != Effect.UNKNOWN` withhold → the two R622 parity tests RED, kind table green.
- make `externalSupertypeUnknownKind` read the CALL's owner instead of the charging supertype's → the two
  R622 tests RED with `sub=[reflect:java.io.DataInputStream.read] sup=[dispatch:java.io.FilterInputStream.read]`,
  which is the trap R683's comment predicted, reproduced.
- drop R714's kind capture → the three-spelling test RED, the rest green.

Each half of the change is protected by a test the other half cannot make pass.

### ⚠ SOUNDNESS R685 FIXED (filed as R672) — a `classify` answer no longer REPLACES the chained dependency's own row

A consumer read **more certainty than the report it was handed**, at the one boundary SPEC §2 exists to
police, and it shipped in 0.39.2. `Candor.crossDepJoin` was gated `effect == null`, so wherever the
classifier had a rule for a member, the dependency's published row for that exact key — sitting in
`crossDeps` under the hash the call site forms — was never read.

MEASURED on the published 0.39.2 jar, org.eclipse.jgit 6.9.0 chained into a consumer calling
`GitHook.call()`:

| | jgit's own published row | the consumer |
|---|---|---|
| `inferred` | `['Clock','Env','Exec','Fs','Log','Net','Rand','Unknown']` | `['Exec']` |
| `unresolved` | `true` | `false` |
| `incomplete` | `['Exec','Fs','Net']` | `['Exec']` |
| `netClass` | `['unknown-host']` | absent |

`deny Fs`, `deny Fs Unknown` and `deny Net` each went **exit 1 → exit 0** against that same dependency
report; `deny Exec` stayed 1 as the control. A direct `PreCommitHook.call()` and
`Hooks.preCommit(r,o).call()` collapse identically, so it was never dispatch-specific.

**Not a jgit rule and not a package-grant rule.** The trigger is a KEY COLLISION: any classify answer,
prefix grant or exact owner, for a member a chained report also publishes. Instrumented over the 112-entry
chained census arm, **1,835 distinct keys across 20 entries** had both a classify answer and a `crossDeps`
entry — 1,807 where the dep row says strictly more than the rule, 1,671 where it carries `Unknown`. The
owners include log4j/slf4j `Logger`, `io.lettuce.core.api.*`, `scala.sys.process.*`,
`com.rabbitmq.client.Channel`, `org.apache.http.client.HttpClient`, netty, groovy `Script` and
`org.eclipse.jgit.util.FS`. The table holds 64 package-prefix grants in all.

**And the engine already contradicted itself on identical source.** IN-SCAN a classify answer UNIONS with
the local resolution: `class Impl implements org.apache.commons.exec.Executor` whose `execute` opens a
socket, called through the interface, reports `['Exec','Net']` in one tree — and reported `['Exec']` the
moment the two classes were split across a scan boundary. CHAINED-ONLY, which is why 452 standalone
census scans had never seen it.

The same guard is fixed in `crossDepJoin`'s second arm, where the external-supertype re-classification
assigns `effect` for a PROJECT owner: `class Sub extends <a modelled dep base>` calling an inherited
method skipped the `nearestDepFn` walk that reads the base's real recorded body.

**THE DIRECTION IT FAILS IN.** `inheritDepFn` only ever unions into `viaCross`, `surfaceIncomplete`,
`unknownWhy` and `edges`, so this adds and cannot subtract. `untypedDepReceiver` — the *disclosure* for a
key nothing answered — stays gated on `effect == null`: a classified call into a library with NO chained
entry gains nothing, because a classifier answer IS an answer and hedging there is the 8–25%
false-uncertainty flood rather than a disclosure.

MEASURED, both arms, `bin/corpus-ab.py`:

* **chained** (112 entries, 8,405 rows/arm, wide key + wide value): **ADDED 0, REMOVED 0, CHANGED 87**
  (61 on the narrow `inferred` key). CONCRETE-EFFECT-LOST **0**. 47 quals gained a concrete effect
  (0.2431% of 19,333 analysed consumer units); 23 new (package, effect) pairs; 3 new (entry, effect).
* **gate-validated, not predicted**: all **47 of 47** scoped `deny <E> <qual>` predictions confirmed
  0 → 1 on both real arms, 0 mispredictions.
* **standalone** (452-jar census, 1,220,848 rows/arm): **BYTE-IDENTICAL**, wide and narrow — a scan with
  no chained report has no row to join, which is the containment claim rather than a flattering zero.

Six rows' `unknownWhy` tags changed OVERLOAD spelling rather than count; that is **SOUNDNESS R686**, a
pre-existing order-dependence found by this A/B and documented on `depTransitiveWhy` — see below.

### SOUNDNESS R686 filed — `depTransitiveWhy`'s "it cannot over-attribute" was false, and its memo is order-dependent

DOCUMENTATION ONLY here; no behaviour change. The §2 report qual `fn` is **not unique per entry** —
measured on log4j-api-2.23.1, 1,740 rows carry 1,327 distinct `fn` values, and
`org.apache.logging.log4j.Logger.debug` alone names **48** rows, one per overload. `depWhyByFn` /
`depCallsByFn` / `depTransWhyMemo` are all keyed on it, so one overload's DIRECT tags (including the
per-hash `dep:<hash>` `Loader.synthesizeReasonlessDepReasons` synthesises) are handed to its siblings, and
*which* sibling's tags a caller sees depends on which entry was queried first. The direction is LOUD —
extra reason CLASSES, never a lost `Unknown` and never a lost `{unresolved}` floor — which is why it is
recorded rather than fixed inside R685's diff: a closed fix needs `fn` to identify an entry and `calls`
names quals, so it is a report-FORMAT question for candor-spec.

### ⚠ SOUNDNESS R674 FIXED (R623 + R624) — the R131 supertype walk's Fs charge now reaches the masking guards and the read/write poison

**R622 is NOT fixed here. It stays OPEN and is re-pointed at R675**, on a ruling recorded in the row: its
repair, as first written, relaxed a real policy form. The details are below because the measurement is
what re-pointed it.

`18752cb` (R131) extended the supertype re-classification to EXTERNAL owners, unioning into `dir` and
**deliberately leaving the `effect` local null** so that `crossDepJoin`, `externalStreamUtility`,
`entryAbstractStream` and `kappaLedger` — all gated on `effect == null` — kept firing. That half was right
and is untouched. What the commit priced wrong is the cost: its comment named ONE precision loss ("the
literal surface") and omitted **three fail-closed consumers**, every one of which stopped firing on
exactly the rows the walk adds. Each reproduced against the pre-fix jar with its classified-spelling
control in the same class and the same scan, the only variable being the static receiver type:

| row | arm (the walk charges) | control (the modelled supertype) | status |
|---|---|---|---|
| **R623** `extractLiteralSurfaces` skipped → both Fs masking guards | `PropertyResourceBundle.getBundle("secret.config")` beside `new File("allowed.txt").exists()`: `paths:["allowed.txt"]`, `incomplete` **ABSENT**, `allow Fs allowed.txt` exit **0** | the `ResourceBundle` spelling: `incomplete:["Fs"]`, exit **1** on AS-EFF-008 | **FIXED** |
| **R624** `fsDirect` never poisoned → `fsFixpoint` seeds from it | `new FileWriter("out.txt").write("x")` beside that bundle read: `fs:["write"]` — "writes but never reads", over a read it had just charged | the `ResourceBundle` spelling: no `fs` claim (PART 31) | **FIXED** |
| **R622** `effectMetadata`'s `Unknown` label skipped → the only reasonless `Unknown` in the engine | `d.read()` on `DataInputStream`: no `unknownWhy`, so `reasonClassesOf` floors it at `{unresolved}` | `f.read()` on `FilterInputStream`: `unknownWhy:["reflect:…"]` | **OPEN → R675** |

**THE FIX ROUTES THE CHARGE, NOT THE LOCAL.** `effect` is still never assigned by that branch, so every
`effect == null` fallback is untouched **by construction** — that is the half a naive fix gets wrong, and
R131's own first cut was caught doing it. The boundary was drawn around the whole consumer set rather
than the three rows in hand (§9): `effect` has SIX consumers in `handleMethodInsn` and they partition
cleanly — four FALLBACKS (`entryAbstractStream`, `externalStreamUtility`, `crossDepJoin` and
**`kappaLedger`**, which R131's own comment did not name and whose `effect == null` arms record the κ
blind spot and the Spring floor `Unknown`), two REFINERS (`effectMetadata`, `extractLiteralSurfaces`).
Mechanically checked: the five `effect = …` sites are byte-identical pre and post. The refiners are
re-run per supertype effect at the ordinary call site with the SAME code the classified path uses: no
second copy of a guard to drift. `supEff` is empty unless the walk fired, so every other call site in the
engine is byte-identical.

**AND THE `Unknown` LABEL IS WITHHELD — one guard, `if (se != Effect.UNKNOWN)`, and it is the whole
difference between this and the first cut.** `effectMetadata`'s only arm that fires on `Effect.UNKNOWN`
is the one tagging `unknownWhy` with `reflect:`; the other two are gated `INJECTION.contains(effect)`
(`{Fs,Exec,Db,Net,Llm,Env,Ipc}` — never `Unknown`) and `effect == Effect.FS`. So the guard subtracts
exactly that label and nothing else — **and it subtracts a label R675 files as WRONG for this hole**: the
java.io filter/buffered delegation the walk lands on is a *dispatch*, by the classifier's own comment.
Routing it anyway moved **918** `Unknown[unresolved]` holes onto `reflect`, **not** onto `dispatch` where
`deny Unknown[dispatch,unresolved]` would still have caught them — that policy lost exactly 918 in the
same sweep — and relaxed `deny Unknown[unresolved]` **alone from 918 violations to 0, flipping 20 of 25
jars FAIL → PASS**. It bought consistency between two spellings *onto the wrong class*; R675 delivers the
same consistency correctly and for free.

The two refiners are independent, **checked by enumerating the writes rather than assumed**:
`effectMetadata` writes `ctx.tainted` / `ctx.unknownWhy` / `ctx.fsDirect`; `extractLiteralSurfaces` writes
`ctx.cmdsDirect` / `ctx.pathsDirect` / `ctx.hostsDirect` / `ctx.tablesDirect` / `ctx.surfaceIncomplete`
and reads none of the first three — it branches only on `effect`, `min`, `owner` and the frame state. So
R623's guards do not need the withheld label, and R624's poison lives on the `effect == Effect.FS` arm the
guard cannot reach. Both refiners write only `computeIfAbsent(…).add(…)` over sets and hold no counter, so
the extra pass is idempotent — **measured, not asserted** (§K): a probe build calling BOTH refiners twice
at EVERY call site produced byte-identical reports over 30 of the highest-reach census jars.

**A/B — `bin/corpus-ab.py`, `~/.candor/census/java`, 452 sha1- and fitness-verified jars, 452/452
compared, 1,220,848 rows per arm, key `entry+package+fn+hash` over a multiset, ALL fields. Pre arm rebuilt
from `04eb782` (sha1 `aa08496…` vs post `f955ecd…`, so the comparison could have failed):**

    ADDED 0    REMOVED 0    CHANGED 6    (0.0005% of post rows)
    inferred-only key:  ADDED 0  REMOVED 0  CHANGED 0     — no effect set moved anywhere
    REACH: R674ROUTE 1,097 hits across 110 of 452 entries  (CANDOR_R674_DEBUG=1)
    verdict buckets: 1 (absent→concrete) 0 · 2 (absent→Unknown) 0 · 3 (concrete LOST) 0 · 4 (other) 6

**All 6 rows are the same single change — `incomplete: absent → ["Fs"]` — and every one was
ground-truthed from `javap`, not from candor's own report.** Five are a classloader `getResource`/`getURL`
delegating to a JDK supertype with the method's own String parameter as the locator, so the surface is
genuinely uncertifiable: `groovy` 3 and 4 `RootLoader.getResource` and kafka `ChildFirstClassLoader.
getResource` are both `invokespecial java/net/URLClassLoader.getResource` on `aload_1`; cxf
`FireWallClassLoader.getResource` is `invokespecial java/security/SecureClassLoader.getResource` on
`aload_1`; plexus `ZipFileResource.getURL` is `invokevirtual java/net/URLClassLoader.getResource` on a
`StringBuilder`-derived name. The sixth, plexus `PlexusIoURLResource.getURL`, is an `interfaceUnion` row
(the type is not in the jar) inheriting the disclosure from that last one. **Zero losses of any field.**

**THE DIRECTION IT FAILS IN — and with the withhold it is nowhere. Every `deny Unknown[…]` form is
byte-identical.** Scan route (what a user runs), the same 25 highest-R674-reach jars the original cut was
priced on, six policy forms × 2 arms × 25 jars = 300 runs, 0 errors:

| policy | pre | post | exit transitions | jars differing |
|---|---|---|---|---|
| `deny Unknown` | 158,243 | 158,243 | `1→1` ×25 | 0 |
| `deny Unknown[reflect]` | 134,831 | 134,831 | `0→0` ×1, `1→1` ×24 | 0 |
| `deny Unknown[reflect,unresolved]` | 135,749 | 135,749 | `1→1` ×25 | 0 |
| `deny Unknown[dispatch,unresolved]` | 146,375 | 146,375 | `1→1` ×25 | 0 |
| `deny Unknown[unresolved]` **alone** | 918 | **918** | `0→0` ×3, `1→1` ×22 | 0 |
| `deny Unknown[dynamic]` | 158,243 | 158,243 | `1→1` ×25 | 0 |

The pre column reproduces the first cut's pre column digit for digit, which is what makes this a
comparison and not a fresh number.

**The gate flip the fix DOES buy is the fail-closed one, and it is calibrated.** On the R623 fixture
scanned alone, `allow Fs allowed.txt` goes **exit 0 / 0 violations → exit 1 / 1 violation**
(AS-EFF-008 on `app.F.viaSubtype`), and `fs:["read"]` → no claim at all (R624). Calibration, because a
policy that cannot fail is not evidence: `allow Fs nothing.txt` fires on **both** arms, so the pre arm's
exit 0 is a real pass rather than a dead check.

**Known interaction, filed as SOUNDNESS R675 and NOT fixed here:** `effectMetadata` labels *every*
classifier-returned `Unknown` `reflect:` (38 rules), including that java.io delegation and
`com.sun.jna.Function.invoke`, which is **native**. Pre-existing, and it applies to both spellings.
**R675 alone will not re-enable R622's two tests** — it moves the supertype spelling only, so
`deny Unknown[dispatch]` would then fire on `FilterInputStream.read` and not on `DataInputStream.read`,
the second-spelling defect with the classes swapped. **Delete the `se != Effect.UNKNOWN` guard and the two
`@Disabled`s in the same change as R675.**

Tests: `SupertypeWalkGuardRoutingTest` — four tests, every arm PAIRED with its classified-spelling
control. Two are live and **2/2 RED with the loop body neutered** (§A). The two R622 tests are
`@Disabled("SOUNDNESS R675 delivers this")` and are R675's acceptance tests unchanged — **proved to be
genuinely blocked rather than silently passing: with the `@Disabled` removed, 2/2 FAIL under the
withhold.** `theWalksFsPoisonsTheReadWriteKind#writeAlone` is the over-charge control and the half that
matters most: the R624 fix works by POISONING, and a poison one call too wide deletes every honest
`fs:["write"]` in the corpus. `./gradlew test` green, `test/smoke.sh` **600 passed / 0 failed** (its 13
R131 arms and 9 over-charge controls included).

### ⚠ SOUNDNESS R595 FIXED — a field-bound callback a CHAINED consumer reassigns now NAMES the member

**The defect, as measured and shipped in 0.39.2.** `Cha#collectFieldLambdaBindings` bound a
`public static` non-final field on exactly the evidence it binds a `private final` one — no visibility
or finality check anywhere in it — and the field-bound branch in `virtualDispatch` returned before
⟨0.39⟩ obligation 1 ever recorded the dispatched member. Against an *unscanned* downstream caller that
is the open-world trade candor-spec `SPEC.md` §4.0 accepts everywhere. **Across a CHAIN it is not**, and
⟨0.39⟩ says so in as many words: *"the implementor is no longer downstream: the consumer supplies it,
and the engine can see it."*

Two arms differing in ONE LINE OF THE LIBRARY, consumer byte-identical:

| library's `afterStage` | `app.Main.main` | scoped `deny Fs Unknown app.Main.main` |
|---|---|---|
| `= () -> { }` (pure default) — BEFORE | `inferred: []`, `unresolved: false`, no `unknownWhy` | exit **0** |
| `= () -> { }` (pure default) — AFTER  | `["Fs"]`, `paths: ["/tmp/candor-r595"]` | exit **1** |
| never written in-scan (control, unchanged) | `["Fs","Unknown"]`, `unknownWhy: ["dispatch:lib.Hooks$Hook.run"]` | exit **1** |

So adding a pure default to a library deleted a disclosure *and* a real `Fs` from every consumer of it.
It no longer does, and the consumer's verdict no longer turns on whether its dependency shipped a
default.

**AN ADDED DISCLOSURE, NOT A REFUSAL TO BIND**, and that direction is stated before the change rather
than after it. The binding stays — dropping it re-opens the ⟨0.35⟩ silence it was written for, and
"bind only what cannot be reassigned" is the CLOSED-WORLD question, which stays behind
`CANDOR_CLOSED_WORLD` (README says where). What is added is `dispatchesOn`, the key the UNBOUND arm
already published and the consumer already knew how to union against, so no new join had to be
invented and **no site loses an effect or acquires an `Unknown`**.

`Cha#externallyReassignableField` is the new predicate and it **fails open** (discloses) on every
uncertainty: an unparseable key, an off-classpath declarer, a field the declaring node does not list.
`Cha#fieldKey`'s existing normalization is what makes the question answerable at all — the key already
names the *declaring* class, so the access flags are a direct lookup rather than a second walk.

**TWO PATHS BECAME ONE (§G, §F1 q7).** The obligation-1 recording was inline at the CHA site and simply
absent from the field-bound one. It is now `Candor#recordDispatchedMember`, called from both, so the
owner qualification, the Object-protocol exemption and the member SPELLING cannot drift apart —
"a key two paths can spell differently" is this family's most-repeated defect. `Cha#fieldReceiverKey`
is the same move one level down: the binding lookup and the reassignability question read the receiver
through ONE piece of stack arithmetic (the R274 slot maths) rather than two.

**A/B — DISCLOSURE-ONLY, AND THE ZERO IS GROUND-TRUTHED RATHER THAN HOPED FOR.**
`bin/corpus-ab.py` (never a fresh `ab.py` — R288), 150 real third-party jars, 145 compared,
**293,482 rows pre and post** (so the corpus is not hollow):

    HEADLINE (--key unit, wide value):  ADDED 0   REMOVED 0   CHANGED 0   (keys +0 -0 ~0)
    every key (unit / pkgfn / fn / fn-last-wins) and the narrow `inferred` key: 0 / 0 / 0

`REMOVED 0` is the claim under test and it is 0 — this change cannot remove a row, because it only adds
to `dispatchDirect`. **REACH, measured rather than inferred** (`CANDOR_R595_DEBUG=1`, the same
convention as `CANDOR_MASK_DEBUG`/`CANDOR_R131_DEBUG`): the field-bound branch fires **26 times over 23
distinct fields** in that corpus, and the new disclosure fires **0 times** — because **all 23 of those
fields are `private`**, checked with `javap` and not with candor's own report (22 `private final`, one
`private` non-final). So the byte-identical A/B is not the flattering kind: the corpus reaches the
branch and the gate correctly declines every instance. Cost on real code: **0 rows of 293,482 (0.00%),
0 jars of 145.**

A separate class-file census of the same 150 jars (49,771 classes, 170,960 fields, parsed directly)
prices the shape rather than the firing: **7,387 SAM-typed fields, of which 207 are non-private and
non-final** — the R595 precondition exists in real code and is not rare; it simply never co-occurs
there with a write-set the taint contract accepts (those 207 are builder fields written from
parameters, which is exactly the case that must NOT bind). The residual this leaves named: the corpus
is 150 STANDALONE library scans, and R595's shape is about a library read as a *dependency*, so the
0-of-145 says the change is quiet on real code, not that the shape is rare in real chains.

**`test/smoke.sh`: the ledger instruction honoured, +13 rows, and BOTH failure directions calibrated.**
The previous revision said *"if the 'today: SILENT' row goes red, R595 is FIXED — invert it, do not
delete it."* Exactly two rows went red and both are inverted in place. Added: the library-side
mechanism row (the bound arm's report must carry `dispatchesOn`), an ARMS-STILL-DIFFER control (the
unbound arm's `unknownWhy` must be present and the bound arm's absent — red if the one-line `sed` ever
stops substituting, and red if the fix ever became a refusal to bind), and an OVER-CHARGE CONTROL pair:
two functions in ONE class, one line apart, differing only in `private static final` vs `public
static`, **both reaching a real `FileWriter` so both rows are present** (an absence control over an
absent row proves nothing) — only the open twin may gain the key. And a CONSUMER-side over-charge
control for the one safety assertion this fix rests on (`assert-audit.sh` flagged exactly that line):
a consumer that calls the same library method but never implements `Hook` publishes no union under the
newly-named key, and reads byte-identically pre and post — no effect, no `Unknown`, gate exit 0. Those
last rows are absence-shaped, and what makes them discriminating is the pair: the SAME library report
gives `app.Main.main` an `Fs` and `app2.Plain.main` nothing.

    fix reverted (`if (false) recordDispatchedMember(…)`)              → 595 passed, 5 failed
    gate a rubber stamp (`externallyReassignableField` → always true)  → 599 passed, 1 failed
    as committed                                                       → 600 passed, 0 failed

Gates, run SERIALLY and alone (the four-way suite and `gate-run.sh` read every engine's working tree):
`./gradlew test` BUILD SUCCESSFUL, `test/smoke.sh` **600 passed / 0 failed**, `ci/self-gate.sh` OK,
`soundness/run.sh 40` **40 passed / 0 failed** with all five probes OK.

### ⚠ SOUNDNESS R131 — a JDK subtype of a modelled type now inherits its supertype's rule

`Candor#handleMethodInsn`'s supertype re-classification was gated on `ctx.byName.containsKey(min.owner)`
— a PROJECT owner — so **no JDK or library subtype of a modelled type ever got the walk**. The effect,
measured on a probe fixture before any code changed: `DataInputStream.read`, `LineNumberReader.read`,
`GZIPInputStream.read`, `ZipInputStream.read`, `JarInputStream.read`, `CipherInputStream.read`,
`GZIPOutputStream.write`/`close` all read **silent-pure**, while `FilterInputStream.read` — the
supertype that declares them, one hop up — reads `Unknown`, which is exactly what that rule's own
comment says it intends. This shape had been patched by hand four times (`MulticastSocket`, `SSLSocket`,
Conscrypt, R130's thirteen) and each enumeration drew its boundary around its own trigger.

**Additive by construction, not by assertion.** The new branch unions into the direct effect set and
deliberately does **not** assign `effect`, because that local gates three downstream branches that only
run when the classifier found nothing — `crossDepJoin` (cross-jar inheritance *and*
`untypedDepReceiver`'s disclosure, both on this very external-owner path), `externalStreamUtility` and
`entryAbstractStream`. The first cut of the change did assign it, and would have suppressed them.

**The denylist is asked of the classifier, not written by hand.** A supertype rule is skipped when it is
OWNER-BLANKET (whole-owner minus carve-outs) rather than verb-gated, detected by classifying a method
name that cannot exist at the same descriptor. **The fabrication this stops is not the one R131
predicted.** `javax.sql.rowset.CachedRowSet`, the sampled source the row names, is not one:
`next()`/`execute()` are *already* `Db` at HEAD via the direct `javax.sql.*RowSet` rule, and the
non-cursor verbs classify null at the subtype and at every supertype. The real source is
`javax.net.ssl.SSLServerSocket extends java.net.ServerSocket` — whole-owner `Net` minus a carve-out
list that could never have named `setNeedClientAuth`/`setUseClientMode`/`setEnabledProtocols`, because
those are declared only on the subtype. Every TLS server's setup code would have become a `Net`
violation. Caught by `SecondSpellingRouteTest#control_sslServerSocketConfigStaysPure`, which was
already in the tree and went **RED** against the denylist-less cut.

**A/B — `bin/corpus-ab.py`, 170 real third-party jars, 111,307 class files, 864,426 analysed units**
(125 from the local Gradle cache + 48 from Maven Central; 3 dropped because they judged nothing, which
the tool refused to count as zero-change). Pre arm = the jar built from `d6419ae`.

    key `unit` (entry+package+fn+hash, multiset), wide value
    ADDED 372   REMOVED 0   CHANGED 3648        (inferred-only: ADDED 372, REMOVED 0, CHANGED 1502)
    rows that LOST an effect: 0
    rows that GAINED Unknown: 1784  (0.206% of 864,426)   [1488 changed + 296 added]
    rows that GAINED Fs:        24  (0.0028%)             [  14 changed +  10 added]
    total rows with an effect-set change: 1874 (0.217%)
    REACH (CANDOR_R131_DEBUG): 301 hits, 68 distinct JDK members across 23 types, 53 of 170 entries

The remaining 66 added rows carry no effect at all — only `declared`/`overdeclared` bookkeeping that
became reportable once a callee gained `Unknown`.

**The 24 `Fs` rows are the only positive claims this makes, and all 24 were ground-truthed from
bytecode** (`javap`, not candor's own report), in two mechanisms:
`org.apache.xmlbeans.XmlError.<clinit>` really executes
`invokestatic java/util/PropertyResourceBundle.getBundle` — and `PropertyResourceBundle` declares no
`getBundle` at all, so the JVM resolves `ResourceBundle.getBundle`, which loads a `.properties` file
(23 rows, xmlbeans); and `org.apache.kafka.common.utils.ChildFirstClassLoader.getResource` calls
`super.getResource` → `invokespecial java/net/URLClassLoader.getResource`, a classpath resource lookup
(1 row, kafka-clients). Both are the same "second spelling of a modelled member" class the engine
already has a test file named for.

The other 66 of 68 reached members are the `java.io` decorator family — `Data*Stream`, `PrintStream`,
`Pushback*`, `LineNumberReader`, `Deflater`/`Inflater`, `GZIP*`, `Zip*`, `Jar*`, `Checked*`,
`java.security.Digest*Stream`, `javax.crypto.Cipher*Stream` — every one `Unknown`.

**Native parity**: the walk reads `Candor#transSupers`, which in a GraalVM image falls back to the
build-time `jdk-supertypes.idx.gz`. Every type in the measured surface is present in that index
(checked directly against the generated resource: 26,771 entries, all 12 probed types found), so the
native binary resolves the same hierarchy the jar does.

`test/smoke.sh` gains 22 rows — the gains, an in-memory over-charge control (`ByteArrayOutputStream`,
`StringWriter`, `CharArrayWriter`, `StringReader`, `StringBuilder` must gain nothing) and the
`CachedRowSet` rows. Revert-calibrated: with the walk disabled, **11 of them go red**
(`577 passed, 11 failed`) while every control stays green.

**Not examined**: `sun.nio.fs.*` (needs `--add-exports`, as R131 already noted), and chained-dependency
types — `transSupers` deliberately does not consult `depSupers`, so a dep type's supers are invisible
to this walk and it cannot fire for them.

### SOUNDNESS R94 answered, and R595 found answering it — a field-bound callback a CHAINED consumer reassigns

R94 asked whether `Cha#collectFieldLambdaBindings` binding a `public static` non-final field on the
same evidence it binds a `private final` one should be **stated** as a closed-world scope limit or
**enforced**. Against an unscanned downstream caller, stated: that is the open-world trade candor-spec
`SPEC.md` §4.0 accepts everywhere ("a downstream implementor is invisible … the accepted trade
everywhere else in this contract").

**Against a CHAINED consumer it is neither — it is a silent under-report, and it is measured.** Two
arms differing in ONE LINE OF THE LIBRARY (whether `public static Hook afterStage` has an in-scan
initialiser), with the consumer byte-identical: the consumer reassigns the field to
`() -> new FileWriter("/tmp/candor-r595").close()` and calls the library's `firePublic()`.

| library's `afterStage` | `app.Main.main` | scoped `deny Fs Unknown app.Main.main` |
|---|---|---|
| never written in-scan | `["Fs","Unknown"]`, `unknownWhy: ["dispatch:lib.Hooks$Hook.run"]`, `paths: ["/tmp/candor-r595"]` | exit **1** |
| `= () -> { }` (pure default) | `inferred: []`, `unresolved: false`, no `unknownWhy` | exit **0** |

So **adding a pure default to a library deletes a disclosure *and* a real effect from every consumer
of it** — the ⟨0.39⟩ toggle, reached through a field rather than through a CHA implementor. A blanket
`deny Fs Unknown` still exits 1, but only incidentally: the consumer's own lambda is reported as its
own row and the *caller* is never judged either way.

No engine change in this entry. The join that makes the correct arm work already exists — the unbound
library publishes `dispatchesOn` and the consumer resolves its own implementor against it — so the fix
shape is to keep publishing that key when a binding came from an externally reassignable field, an
added disclosure rather than a refusal to bind. `README.md` names both halves as a **named miss**
(candor-spec §7 item 7) and says where enforcement would belong (`CANDOR_CLOSED_WORLD`) instead of
implementing it. `test/smoke.sh` gains 7 rows pinning the toggle, calibrated by pointing the unbound
arm at the bound report: **4 of them go red** (`562 passed, 4 failed`) and the real run is
`566 passed, 0 failed`. If the "today: SILENT" row ever goes red, R595 is fixed — invert it.

### §9 SWEEP — candor-ts SOUNDNESS R558's class, asked of java: **CLEAN**, and now pinned

candor-ts lost the whole report ROW for `[n].map(d.roll)` where `d` is interface-typed (R558), and
candor-rust lost the dispatch KEY for `xs.front().map(Buf::chunk)` (R549 mechanism B) — two engines,
one question, the same day. "Filed against one engine" has been a poor guide to scope, so the
QUESTION was translated rather than the defect: **a method reference to an INTERFACE member, passed
as a value rather than called.** Measured 2026-09-23 against candor-java 0.39.2 and it is **clean** —
`d::roll` (class implementor), `L::roll` (lambda implementor) and the unbound spelling all carry
`inferred: ["Fs"]`, alongside the plain-static, class-member and CALLED-member controls, and
`pure Main.refDeclared` exits 1 over the write. No engine change; `test/smoke.sh` gains the fixture so
the result is durable rather than a note. It is clean because java reads bytecode and
`invokedynamic`/`LambdaMetafactory` names the target in the constant pool — which is also why a future
change to the indy handling could quietly stop it being clean, with ABSENCE, the sin's own signature,
as the only symptom.

**Calibration (§1b), in the same commit**, and both halves of it caught a real defect in the fixture:

- The twin with every implementor emptied must DROP the charge, or the positive rows could not have
  discriminated a working engine from one that charges on sight of a method reference. The first cut
  wrote that twin to `MainPure.java` while the class stayed `public class Main`, so **javac compiled
  nothing behind a `2>/dev/null` and all three `absent` rows passed over an EMPTY report.** The gate
  row (`--policy` exit 2, "cannot read a report") is what caught it, so it stays a gate row and not a
  grep, and the twin now pins `analyzed.count > 0` (SOUNDNESS R242, one level down).
- Every row reads `inferred` **and nothing else**. Grepping the whole row object matched
  `declared: ["Fs"]` — the ⟨0.24⟩ CONTRIBUTES field, which stays populated when `inferred` empties —
  so the calibration arm went red over a correctly-pure engine, and the positive arms would have
  passed for one that had lost the effect entirely. A key satisfiable by a neighbouring field is the
  vacuous-guard class.

Gates run serially on this tree: `compileJava`, `gradlew test`, `test/smoke.sh` (**559 passed, 0
failed**), `soundness/run.sh 40`, `soundness/reentrancy.sh`, `shadowJar`, `ci/self-gate.sh`,
`soundness/run_kotlin.sh` (16/16), `verifyNativeImageResources`, `shadowJar nativeParityClasses` — all
green. `nativeCompile` and the `./dist/… --version` asset check were NOT run: this machine has no
GraalVM (`native-image` absent from the 17.0.14-amzn JDK), and they are left to CI. The diff is
`test/smoke.sh` + this file — no production code — so it cannot move a native build.


### SOUNDNESS R547 — the README claimed CHA coverage a chained, zero-implementor foreign dispatch does not have

`README.md`'s dispatch section said *"All other dispatch — including over external interfaces with
project impls (`java.util.Iterator`) — is still CHA-resolved,"* which a reader takes as coverage of a
foreign interface with no visible implementor too. It isn't: verified first-hand on a two-package
fixture (a dependency `iface` declaring `Backend` with zero implementors, a consumer `App.appSize`
dispatching on it directly) — unchained, the call discloses via the coverage ledger
(`invisible: ["iface"]`); with `iface`'s report on `CANDOR_DEPS`, the same call reads `inferred: []`,
`unresolved: false`, no `unknownWhy`, though `dispatchesOn` is still present. Silent purity, not a
missing measurement. This is documentation-only — no behaviour changed — but candor-spec §4 permits the
silence ONLY if it's named as a miss (§7 item 7), and the README instead implied coverage. Fixed to state
what the engine actually does, matching candor-rust's README:181 model. SOUNDNESS R547.

## [0.39.2] — 2026-09-22

- `jbang-catalog.json` points at the v0.39.2 release jar. The pin is moved AFTER the release exists,
  never with it: at 0.24 a jbang pin naming a release that had not been created 404'd for every user while
  `release-preflight [3]` stayed green, because a pin SAYING the right version is a different question from
  the thing it names existing.


### ⚠ SOUNDNESS R530b — a LAMBDA was never an implementor, and the empty-CHA test is what armed the disclosure

`Cha#chaTargets` answers "which project bodies implement this member" by walking loaded `ClassNode`s. A
Java lambda has none: javac emits its body as a synthetic `lambda$…` method on the CAPTURING class and
binds it to the interface at runtime through `LambdaMetafactory`. So a lambda was never in any implementor
set this engine built — and neither `ReportWriter#unionCandidates` (which enumerates `ClassNode`s with
foreign supertypes, and skips `ACC_SYNTHETIC` members besides) nor the ⟨0.39⟩ consumer join could see one.
**The class is `index != walk`, not "an implementor the engine cannot NAME": java can name
`app.Widget.lambda$fire$0` and does analyse its body.**

With ZERO named implementors that cost nothing, because every arm that discloses an unresolvable dispatch
is armed by an EMPTY candidate set. **The sin is the TOGGLE.** Adding one unrelated, pure
`class Repaint implements Runnable` makes the set non-empty, the disclosure goes silent, the dispatch
resolves to the pure sibling, and the dispatching method is reported ABSENT — a §2 rule 3 claim of purity
over a real socket:

    static void dispatch(Runnable h) { h.run(); }         // handed () -> socket.connect()
    zero implementors  ->  ['Unknown'] unresolved:true ['callback:java.lang.Runnable.run']
    + one pure sibling ->  ABSENT from functions[]        <- the cardinal sin

Cross-package it is worse: three packages, one variable — `() -> {…}` versus `new Handler(){…}` — and the
lambda arm's consumer `app.App.go` was ABSENT with `deny Net`, `deny Net Unknown` and `pure` ALL exit 0,
while the anonymous-class control read `['Net']` and exited 1 on all three.

**Four sites build an implementor set, and the audit boundary was not drawn around the trigger.** The row
arrived with two arms; a sweep of every `chaTargets` caller found four that propagate effects, all four
closed here:

  1. the in-scan virtual dispatch (`Candor#virtualDispatch`);
  2. an UNBOUND abstract project method-ref CHA-fanned at its creation site (`list.forEach(H::go)`);
  3. a SAM-forwarding method-ref at the same site (`list.forEach(Runnable::run)`);
  4. the published `interfaceUnion` entry — plus a new ARM 3 key in `unionCandidates` for an abstraction
     NO class in the scan implements.

**Three further `chaTargets` callers were examined and deliberately LEFT ALONE**, because each reads
emptiness as *"disclose"* and widening it would DELETE a disclosure: the abstract-dep-Unknown suppression,
`untypedDepReceiver`'s conjunct 4, and the Object-protocol reentry walk (exempt by §4, and unreachable
through `LambdaMetafactory` anyway). For the same reason the new index is a SEPARATE map rather than a
union into `chaTargets`: the ⟨0.35⟩ attempt at that broke four `PrivateFunctionalParamForwardingTest`
cases, whose gate runs only on an empty candidate set.

**WHICH DIRECTION IT FAILS IN, and the first version of it failed in the other one.** Folding the lambdas
into the union's `impls` BEFORE the fan-out bound was computed let bodies this scan had actually SEEN push
entries past `CHA_FANOUT_LIMIT`, and the entry then published a bare `Unknown` in place of its precise
union: **49 rows lost their effects on the 372-jar corpus**, `org.jooq.RecordMapper.map` among them
({Clock, Db, Fs, Log, Rand, Unknown} -> {Unknown}) — a consumer-visible trade of an effect set for a
hedge, which is where a scoped `deny Db` stops firing. A widening must not be able to DELETE what it
widens, so every site now prices the bound on the CHA alone and drops the lambdas in favour of an ADDED
`Unknown` when they would carry the total past the limit. Re-measured: **zero rows lose anything.**

**A/B, `bin/corpus-ab.py`, 372 jars (`soundness/lib`), PRE = build/libs/candor-java-0.39.0-all.jar proven
to be HEAD (no source newer than the jar), 371 compared / 1 excluded (a pre-existing pre-arm failure on
grpc-context):**

    entry+package+fn+hash, multiset, WIDE      ADDED 2765   REMOVED 0   CHANGED 50047
    entry+package+fn+hash, multiset, inferred  ADDED 2765   REMOVED 0   CHANGED  9743

    of the 50047 CHANGED rows:  40304 moved only non-`inferred` fields (invisible 29649, declared 7660)
                                 4869 gained ONLY Unknown
                                 4589 gained ONLY effect(s)
                                  285 gained BOTH
                                    0 LOST anything
    ADDED: 741 Unknown-only, 70 effect-only, 534 both, 1420 with an empty `inferred`

    REACH (counted in the changed branches, instrumented build):
      in-scan dispatch      9111 hits / 154 entries
      union publication     1860 hits / 192 entries      (past the bound: 270 / 87)
      unbound method-ref     207 hits /  25 entries
      SAM-forwarding ref      70 hits /  30 entries
      consumer join (⟨0.39⟩)    0 hits /   0 entries  <- SAFETY-ONLY on this corpus

**The consumer-join leg has ZERO corpus reach and that is said here rather than discovered later:** every
jar is scanned standalone with no chained deps, so obligation 3 never runs. Its evidence is the
`chainedApp` fixture in `SamLambdaImplementorTest` and conformance PART 92 `c8_body_local_implementor`,
not the A/B.

Ground-truthed from BYTECODE, not from candor's own report: `org.jdbi.v3.core.ConnectionFactory` is a SAM
whose only implementors in jdbi3-core are lambdas in `Jdbi` calling `DriverManager.getConnection`; the
published entry went ABSENT -> `['Db']`. `spring-data-redis`'s `InitialBackoffExecution.nextBackOff`
dispatches on a `BackOffExecution` field and now also edges to
`RedisMessageListenerContainer.lambda$handleSubscriptionException$17`, whose body really does call
`Log.info` — the same over-approximation bounded CHA already makes for the two named sibling records it
edged to before.

**R183's over-charge does NOT transfer, and that was measured rather than argued.** The row's brief
warned that widening `isJdkFunctionalSam` over-charges `map(Iterable::iterator)` / `map(Principal::getName)`.
This change never touches that predicate's membership — it widens only the branch that has ALREADY decided
it resolved the question. On a fixture holding all five of R183's named controls (`Iterable::iterator`,
`Principal::getName`, `String::trim`, `CharSequence::length`, `Objects::nonNull`) beside effectful
`Function`/`Runnable`/`Supplier` lambdas, the instrumented build fires **zero** times and both arms' reports
are identical — those rows stay absent. Add one project consumer of the same SAM
(`static String call(Function<String,String> fn) { return fn.apply("h"); }` with one pure named
implementor) and the probe fires once and `Use.call` goes ABSENT -> `['Net']`: the toggle, inside the
`java.util.function` family the R183 note is about, closing in the intended direction.

**Conformance, both arms declared against this row are now PASSING XFAILS and must be RETIRED in
candor-spec:** PART 87 `argstore:one` (`P87_XFAIL`) and PART 92 `c8_body_local_implementor` java. All four
PART 87 over-charge controls stay green, including `java-pure-argstore` — and that control is what decided
the shape of the fix: a blanket hedge passes the sin arm and fails the control, so this COMPLETES the
candidate set rather than disclosing. Incidentally, PART 87's `mrefhof` `one` arm (SOUNDNESS R179,
committed red) moved from a disclosed `Unknown` to `Fs` — site 3 resolves it.

**Incremental-refresh coverage, because this is R163's class one index over.** The new index is a
whole-program pre-pass INPUT derived from other classes' BODIES, so class A's cached delta depends on
class B's body — the one thing the structural digest does not cover. `Refresh#wholeProgramDigest` renders
it, and `bin/refresh-equiv.sh` gains a fourth axis that proves it. Calibrated per §1b: with the
`samlambdas` block removed the axis reads

    ── sam-lambda axis       FAIL — a class whose BODY added a lambda implementor was replayed from cache
         Disp.dispatch comes back PURE over a program that writes a file.

and with it restored, `sam-lambda axis OK (cache engaged: reused 5 on the unchanged rerun)`.

`SamLambdaImplementorTest` — 10 cases. 7 were run RED against the pre-fix source before the fix landed;
the other 3 are CONTROLS that must pass in both directions (a pure lambda through the identical shape
gains nothing and is not hedged; the zero-implementor `callback:` disclosure is untouched; the key
spelling is pinned for both the inline-lambda and method-reference forms).

### ⚠ SOUNDNESS R526/R530a — the peek parsed the policy with an EMPTY alias vocabulary

`Unknown[<alias>]`, where the alias comes from a `.candor/config` `unknown-alias` line, was a POLICY
ERROR inside the ⟨0.30⟩ peek while the gate one line later enforced that same policy without complaint.
The peek therefore returned before setting `answered`, and the report carried **no `outOfScope` and no
`scannedUnder` at all**, with every excluded class marked `peeked: false`.

The cause is a thread boundary, not a parser: `ctx().unknownAliases` is THREAD-LOCAL (LB-1b) and the peek
runs on its own `candor-peek` thread, whose `AnalysisContext` starts empty. `Policy.parsePolicy` reads
that map as its **only** context input. The main thread resolves the vocabulary (`policyVocabularyFor`,
anchored at the POLICY file) into its own context just before calling `peekExcluded`; nothing carried it
across. The source-file inventory two lines above is captured for exactly this reason — the alias map
was simply never added to that list.

Same root cause as candor-rust's R525 and the OPPOSITE failure direction: rust took a real violation from
exit 2 to exit 0, java refuses and fails CLOSED. Nothing went green; what was lost is the ⟨0.30⟩
disclosure the rung exists for — the operator is told the verdict is INCOMPLETE and not which unit is out
of scope.

- **Fix:** copy the resolved gate-side map on the calling thread and install it on the peek thread before
  the parse. Copied rather than re-derived from `peekConfig`: that is the TARGET's config, and a policy
  living outside the scan root resolves its aliases from a different file.
- **Calibrated.** `FileSetScopeTest#thePeekResolvesAConfigDefinedUnknownAliasExactlyAsTheBuiltinClass`
  was written first and run RED at `f2749b1`: *"R530: the alias resolved for the gate, so the peek
  answered under a policy that STOOD — an absent key here says the peek refused a policy nobody else
  refused"*, over a report whose keys were `[candor, packages, resolves, analyzed, excluded, functions]`.
  Green after the fix. The discriminator is a CONTROL ARM, not the key's presence: `Unknown[corp]` with
  `corp = unresolved` must answer exactly as `Unknown[unresolved]` — same `outOfScope`, same
  `scannedUnder`, same exit.
- **Conformance.** `conformance/part.sh 55`, `deny-unknown-alias` java cell: pre-fix `outOfScope` ABSENT,
  `scannedUnder` ABSENT, both classes `peeked: false`; post-fix 2 findings, `scannedUnder`
  `{"deny": ["deny Net Unknown[unresolved]"]}` — the alias EXPANDED, byte-identical to the
  `deny-unknown-class` cell. The part now reports **XFAIL-PASSING**: `candor-spec`'s
  `gen_policy_matrix.py` XFAIL line `("java", "deny-unknown-alias")` must be RETIRED.
- **A/B, `bin/corpus-ab.py`, 5 repo-root entries over real third-party jars** (commons-lang3, gson,
  jackson-core, joda-time, sqlite-jdbc, each as `classes/` + the jar under `libs/`, under
  `deny Net Unknown[corp]` with `corp = unresolved`): headline `--key unit`, wide value,
  **ADDED 0 REMOVED 0 CHANGED 0**, and **REACH 5 hits across 5 entries** on an instrumented post arm.
  That zero is the OVER-CHARGE CONTROL and nothing more — corpus-ab keys on `functions[]` rows and this
  fix moves envelope keys, so it is structurally blind to the recall side.
- **The recall side, measured on the same 5 entries as an envelope diff:** `outOfScope` ABSENT → 0/1/3/0/28
  findings (**32 real out-of-scope disclosures withheld pre-fix**), `scannedUnder` ABSENT → set, and the
  archive class `peeked: false` → `true` on all five. `functions[]` unchanged (1 row each, both arms), exit
  1/1 on both arms.

### ⚠ SOUNDNESS R498 — opening a git repository with JGit forks `git`, and candor answered `Fs`

`org.eclipse.jgit.api.Git.open(File)` was classified `Fs`. The call reaches a real
`new java.lang.ProcessBuilder(String[]).start()`. This is the [[R494]]/[[R496]] WEAKER-CLAIM class rather
than an absence: `Fs` is a positive, entirely plausible answer for "open a repository", so no disclosure
channel contradicted it and nothing anywhere said the `Exec` was missing.

- **The chain, `javap -c` with method context over org.eclipse.jgit-6.10.0:** `Git.open(File)` →
  `Git.open(File,FS)` → `RepositoryBuilder.build()` → `new FileRepository(builder)` →
  `SystemReader.getInstance().getUserConfig()` → `getSystemConfig()` →
  `SystemReader$Default.openSystemConfig(Config,FS)` → `FS.getGitSystemConfig()` →
  `FS.discoverGitSystemConfig()` → `FS.readPipe(File,String[],String)`, whose body is
  `new ProcessBuilder(argv); .directory(f); .start()`.
- **MEASURED on a consumer compiled against the real jar, library OUT of scope.** Pre-fix
  `inferred: ["Fs"]` and `deny Exec` / `deny Exec Unknown` BOTH exit 0; post-fix `["Exec","Fs"]` and both
  exit 1. **Calibration on the same tree, same jar, same policy file:** a sibling doing
  `new ProcessBuilder("id").start()` reddens `deny Exec` in both arms, so the pre-fix exit 0 is an
  under-report and not a broken scan.
- **CONFIRMED AT RUNTIME, not only by `javap`.** The same consumer run with a logging `git` shim first on
  PATH forks **twice** from that one call: `git --version` and
  `git config --system --show-origin --list -z`. With **no** `git` on PATH it forks
  `bash --login -c "which git"` instead. **Which arm fires is decided by the machine's PATH, never by
  anything in the caller's code** — precisely the input candor cannot see — so the sound answer is
  disclosure, exactly as R496 settled for the AWS credential chain. There is no arm that forks nothing.
- **SEVERITY: a DISCLOSED under-report and a live gate bypass, NOT a cardinal sin.** `org.eclipse` is not
  in `Rules.KAPPA_COVERED_PREFIXES` — measured rather than read off the list: the pre-fix report carried
  `invisible: ["org.eclipse.jgit.api"]` and the coverage advisory alongside the `Fs`. That is R480's
  direction, not R486/R509's.
- **VERSION RANGE (R508 — the classifier cannot see a version).** Fifteen published jars measured by
  compiling and RUNNING the consumer against each under the shim. `Git.open(File)` does not exist in
  1.3.0/2.0.0/3.0.0. Every version from **3.7.1 through 7.3.0** forks — 3.7.1, 4.0.0, 4.5.0, 4.11.9,
  5.0.0, 5.5.0, 5.13.3, 6.0.0, 6.5.0, 6.10.0, 6.10.1, 7.0.0, 7.3.0. 3.7.1 is the only one that forks
  *nothing* when git is on PATH, and it still forks `bash --login -c "which git"` when git is absent.
  4.0.0–5.5.0 spell the second fork `git config --system --edit`; 5.13.3 and 6.x/7.x spell it
  `git config --system --show-origin --list -z`. So unlike commons-exec (R499/R508) there is **no**
  published version for which this charge is an over-charge on every machine.
- **The fix is a co-emission, not a replacement.** `classify` returns ONE effect, so `Git.open` keeps its
  `Fs` at the table and gains `Exec` in `Candor.handleMethodInsn`. Both halves are pinned, because an
  `Exec` that arrived by displacing the `Fs` would be a sideways move that quietly passes `deny Fs`.
- **The boundary is stated and justified, and it is not drawn around the row's own instance.** The same
  funnel is reached by every spelling of "give me a Repository" — `FileRepositoryBuilder.build()`,
  `RepositoryCache.open()`, `Git.init()…call()`, `CloneCommand.call()` — and by
  `SystemReader.getUserConfig()`/`getSystemConfig()` and JGit's own `FS` subprocess surface
  (`readPipe`, `runProcess`, `runInShell` — the payload CARRIER — `execute`, `discoverGitExe`,
  `discoverGitSystemConfig`, `getGitSystemConfig`, the hook runners). Each of the entry points was run in
  a fresh JVM under the shim and each forked on both PATH arms; `CloneCommand.call()` is `javap`-derived
  (it needs a remote) and calls `init()` → the same build.
- **Why this is an ENUMERATION and not R480's whole-type-plus-denylist, said plainly.** R480 mandates the
  denylist shape because an omitted member of a κ-COVERED namespace is SILENT. `org.eclipse` is not
  covered, so a member this predicate misses keeps its honest `invisible` floor — the condition R480's
  mandate depends on does not hold here. Charging the whole of `org.eclipse.jgit` `Exec` would put that
  label on `ObjectId`, `Ref`, `RevWalk` and the config parser, polluting the body-side ground truth every
  weaker-claim instrument reads; R499 is what that costs.
- **Two carve-outs, each derived rather than guessed.** `FS.detect()`/`detect(Boolean)` select the
  platform implementation and fork nothing (`javap` shows only `FS$FSFactory.detect`; a consumer touching
  `FS.detect()` and `FS.DETECTED` recorded **zero** forks on both arms), and `FS.searchPath` is a regex
  split over `$PATH` plus `File` existence checks. Both are pinned as controls.
- **A SECOND MECHANISM, found by sweeping the class rather than stopping at the entry point the row was
  filed from: a jgit COMMIT runs the repository's own `.git/hooks/*` scripts.** MEASURED — a consumer
  doing `Git.init()…call(); add(); commit().setMessage(m).call()` against a repository carrying an
  executable `.git/hooks/pre-commit` recorded the hook RUNNING (three forks in that JVM: the two config
  forks plus the hook). `javap -c` with method context gives the rest: `CommitCommand.call()` calls
  `Hooks.preCommit(..).call()`, `Hooks.commitMsg(..).call()` AND `Hooks.postCommit(..).call()`;
  `Transport.push(..)` calls `Hooks.prePush(..)` and hands it to `PushProcess.execute`, which calls
  `PrePushHook.call()`; `PushCommand.call()` reaches `Transport.push`. Whether a hook FILE exists is a
  property of the repository on disk, never of the caller's code — the same argument as the PATH arms,
  and the same answer. `org.eclipse.jgit.hooks` is charged WHOLE-PACKAGE (six types, every one of which
  exists to run a hook script; the payload-carrying setters are deliberately not carved out), plus
  `CommitCommand.call`, `PushCommand.call`, `Transport.push` and `PushProcess.execute`. The control that
  keeps it honest: `add().call()` — the same verb one command over — runs no hook and stays `Exec`-free,
  as does `Transport.fetch`.
- `JgitRepositoryOpenExecTest` — 7 tests, falsified against the same tree twice: with the repository half
  made inert **3 fail and the 2 over-charge controls pass**; with the hook half made inert **2 fail**.
- **A/B, `bin/corpus-ab.py`, wide key and wide value, 373-374 of 375 entries** (grpc-context-1.64.0.jar
  fails in BOTH arms), ~1,497,88x rows per arm. Repository half: **ADDED 0, REMOVED 0, CHANGED 48**. Hook
  half on top of it: **ADDED 9, REMOVED 0, CHANGED 32**. **Zero rows lost a direct or inferred effect in
  either run**, and no library other than jgit moved at all. Every new charge traced to a body with
  `javap`: `Monitoring.registerMBean`, `SHA1.fromConfig`, `LsRemoteCommand.translate` and
  `FS_POSIX.supportsAtomicCreateNewFile` all reach `SystemReader.getUserConfig()`;
  `FS_Win32_Cygwin.resolve` forks `cygpath --windows --absolute` outright; and `MergeCommand`,
  `RebaseCommand`, `CherryPickCommand` and `RevertCommand` gained `Exec`+`Fs` because they commit, which
  runs the hooks. The 9 ADDED are the six hook CONSTRUCTORS plus three internal read-backs — over-charges
  in the loud direction, priced in the rule's own comment rather than left for a reader to find.
- **CORPUS REACH IS ZERO and that is the finding, not a caveat**: of the 372 jars in `soundness/lib` only
  jgit's own references `org/eclipse/jgit`. Both A/Bs are **SAFETY-ONLY**; the compiled consumer is the
  evidence.
- **RESIDUAL, swept and stated.** Every class in the 6.10.0 jar was enumerated for a body call to `FS`'s
  fork surface. Beyond `FS` and `hooks.GitHook` there are five callers, all forking from PRIVATE methods
  behind a public API this fix does not name: `DirCacheCheckout.runExternalFilterCommand`,
  `PatchApplier.filterClean`, `WorkingTreeIterator.filterClean` (the gitattributes `filter.*.clean`
  driver — it runs a program the REPOSITORY names), `internal.diffmergetool.CommandExecutor.run`, and
  `TransportLocal.spawn` (`git-upload-pack` over a `file://` URI). Closing them means charging
  `CheckoutCommand.call`, `ApplyCommand.call` and a local `fetch` — the most common jgit operations there
  are — and **none of those was run**. An unrun widening is a guess; the `invisible` floor is a
  disclosure. Left open deliberately and recorded in the rule so the next reader does not mistake the
  absence for a purity finding.
- **One correction to the row's wording, measured:** `FS.DETECTED` / `FS.detect()` fork NOTHING (zero on
  both PATH arms). The fork is not at FS SELECTION — it is at repository materialisation, through
  `FS.getGitSystemConfig`.

## [0.39.0] — 2026-09-20

- **`jbang-catalog.json` points at the 0.39.0 shadow jar**, resolved (HTTP 200) before being pinned.

### SOUNDNESS R508/R509 — a standing "does the rule still FIRE?" probe, and R508's two named version gaps closed

R509 shipped because a κ rule derived from one jar went on pointing at a class the library had moved:
Exposed 1.0.0 renamed `org.jetbrains.exposed.sql.QueriesKt` to `org.jetbrains.exposed.v1.jdbc.QueriesKt`,
every `owner.equals` missed, and because `org.jetbrains` is κ-COVERED the fall-through `null` was a
**certified purity claim** over a complete data layer. Its **corpus reach was ZERO** — no jar of 372
references `org/jetbrains/exposed/v1` — so the A/B could never have found it.

- **New: `bash soundness/rule_fires.sh`** (`soundness/kappa_census/RuleFireProbe.java` +
  `rule_fires.py`). For each κ-covered library it downloads **one** jar — the latest published release —
  enumerates its members with ASM, asks `Classifier.classify` about each, and asserts that **at least one
  rule still matches**. A package rename takes that count to zero. It is deliberately NOT a second
  census: no N-jar enumeration, no per-version sweep, one question of one jar.
  - **Scope: the κ-COVERED prefixes only.** On a non-covered prefix (testcontainers, `net.bramp`,
    commons-exec, zt-exec, im4java) a rename floors the call to `invisible` and is DISCLOSED. Coverage is
    the only place a rename is a cardinal sin, so it is the only place the download cost is justified.
  - **In-scope set is authority-derived, not parsed out of `Classifier.java`:** a library is in scope iff
    its pinned jar in `soundness/lib` already matches ≥1 rule. A prefix that is pure by grant has a
    baseline of 0 and can never raise a phantom. **84 of the 372 jars are in scope.**
  - **CALIBRATED IN BOTH DIRECTIONS**, against the defect that motivated it, by
    `bash soundness/rule_fires.sh --calibrate`: the PRE-R509-fix classifier (compiled from `92994fd`,
    the rules exactly as shipped) × exposed 1.5.0 matches **0** and the gate exits **1**; the fixed
    classifier × the same jars matches **265** and the gate exits **0**; and the control — the pre-fix
    classifier against its OWN version, exposed 0.52.0 — matches **209**, which is what makes the zero
    mean something rather than being a probe that prints zero for everything.
  - **Cost, measured: 33s wall clock and 83 MB over 71 downloads from a cold cache, 17s warm.** That is
    cheap, but the run is **not hermetic** — its verdict depends on what Maven Central published today,
    not on the commit — so it belongs in a **scheduled/manual sweep, not a blocking PR gate**: a red
    lands independently of any change, and a PR gate that goes red for reasons the PR did not cause is
    the shape that gets disabled.
  - Two zeros on its first real run, **both adjudicated as module consolidations, with the evidence in
    the denylist entry**: `exposed-core` 1.x is the pure AST after the execution surface moved to
    `exposed-jdbc` (which matches 239), and `ktor-server-host-common-jvm` 3.6.0 is a **one-class
    compatibility stub** (`StubKt.stub(); 0: return`) after Ktor 3 folded it into `ktor-server-core`
    (58 → 115 matches). 82 of 84 passed untouched.

**R508 named two carve-outs it had checked at fewer versions than the library has. Both are now closed.**

- **ffmpeg-cli-wrapper — CLEAN across all 13 published versions** (0.1 … 0.9.2; the sweep covered 6).
  Re-derived with `javap -c`, method-scoped: the six named pure types (`FFmpegBuilder$Verbosity`,
  `$Strict`, `FFmpegJob$State`, `StreamSpecifier`, `StreamSpecifierType`, `MetadataSpecifier`) hold
  **0** IO or charged-type targets in every version, and every no-arg declarer of the three read-backs
  (`getPath`, `getState`, `getOverrideOutputFiles`) is a field read — the only apparent exception,
  `FFprobe.getPath()` from 0.6 on, is `super.getPath()` onto `FFcommon`'s own field read. The filter was
  calibrated rather than trusted: pointed at `FFcommon`/`FFmpeg`/`RunProcessFunction` on the same jars it
  flags 9/28, 22/71 and 30/85 members.
- **⚠ ehcache — WRONG, and silent.** The `org.ehcache.xml` gate charges `URL`/`URI` → `Net` and
  `File`/`Path` → `Fs` and claims everything else pure. It was derived at **3.10.8**, where the XML
  source entry point takes a `URI`. `javap -c` over **all 56 published 3.x releases** says it did not
  always: `ConfigurationParser(String)` in **3.0.0–3.5.3** and `public ConfigType parseXml(String)` in
  **3.6.0–3.6.3** both reach `DocumentBuilder.parse(Ljava/lang/String;)` — the document at that systemId
  — and a `String` is invisible to that gate. `org.ehcache` is κ-COVERED, so the `return null` was a
  certified purity claim, not a disclosure.
  - **MEASURED on a consumer compiled against the real ehcache-3.6.0 jar, library OUT of scope**, arms
    differing only in `Classifier`: pre-fix `functions: []`, `coverage: null`, `invisible: null`, and
    `deny Fs`, `deny Unknown`, `deny Fs Unknown` and `deny Net` **all exit 0**; post-fix `Fs` and
    `deny Fs` exits 1. The instrument was calibrated — a `Files.readAllBytes` control on the same tree
    reddens `deny Fs` at exit 1 through the PRE arm.
  - **The reach is narrower than the κ table suggests, and the narrowing is measured, not assumed:**
    `ConfigurationParser` is **package-private in 3.0.0–3.5.3** and only becomes `public` at 3.6.0, so
    no external consumer can reach the constructor on those 21 releases. The consumer-reachable window
    is **3.6.0–3.6.3**.
  - `Fs` rather than `Net` because a systemId is a path far more often than a URL, and the SAXBuilder
    rule already settles `String systemId → Fs`. **The price, stated:** on an `http://…` systemId this
    answers `Fs` where `Net` is the truth — a mislabel, not a silence.
  - **A/B over 371 jars, 1,497,879 rows per arm, `bin/corpus-ab.py`, wide key and wide value:
    ADDED 0 — REMOVED 0 — CHANGED 0. That is ZERO REACH, not inert, and it is measured:** exactly one
    jar of the 372 holds any `org.ehcache` class (3.10.8), and no constant pool in the corpus names
    `parseXml(Ljava/lang/String;)Lorg/ehcache/xml/model/ConfigType;`. The corpus pins one version per
    library — R508's blind spot exactly, and the same reason R509's fix had zero reach.
  - The fix costs nothing from **3.7.0** on: neither member exists there with a `String` parameter,
    enumerated with javap over all 56 releases rather than read off a changelog.

### ⚠ SOUNDNESS R508 — the VERSION-BLINDNESS sweep: every `javap`-derived carve-out re-derived across published versions

A κ rule is keyed on owner + method and cannot say *"this owner forks in ≤1.2 and does not in ≥1.3"*,
so a rule derived from the single jar that happens to sit in `soundness/lib` is a candidate to be wrong
for some version someone is actually using. That is how R506 shipped. Every carve-out added by R480,
R486, R487 and R493 was re-derived with `javap -c`, method by method, across the published range.

**Two were wrong, and both are fixed in the loud direction — an over-charge, never a silent carve-out.**

- **Exposed 1.x was SILENT — a cardinal sin, and the worse of the two.** The R493 rules were keyed as
  `owner.equals("org.jetbrains.exposed.sql.QueriesKt")` &c. against exposed **0.52.0**. Exposed **1.0.0**
  moved the whole library one segment down and renamed the module —
  `org.jetbrains.exposed.v1.jdbc.QueriesKt`, `…v1.jdbc.JdbcTransaction`,
  `…v1.jdbc.transactions.TransactionsKt` — so every owner-equals missed. `org.jetbrains` is a κ-COVERED
  prefix, which makes the resulting `null` a **certified purity claim, not a disclosure**.
  MEASURED on a consumer compiled with kotlinc 2.4.10 against the real exposed 1.5.0 jars, library out of
  scope: `0 functions reach effects`, `analyzed.count: 16`, `coverage: null`, `invisible: null`, and
  `deny Db`, `deny Unknown` and `deny Net` **all exited 0** over `Database.connect` + `transaction{}` +
  `insert` + `selectAll` + `SchemaUtils.create` + `JdbcTransaction.exec`. The same source shape against
  0.52.0 — same candor binary, same kotlinc — reported **9 functions `Db`** and `deny Db` exit 1; a
  `DriverManager.getConnection` control reddens the same tree. **Fixed** by keying on the class's simple
  name and the module-relative package segment, both scoped inside `org.jetbrains.exposed.`. Post-fix the
  1.5.0 arm reports the same 9 rows as the 0.52.0 arm. **The price, stated:** the key is looser, so a
  future `QueriesKt`/`SchemaUtils` anywhere under `org.jetbrains.exposed.` is charged `Db` sight-unseen,
  including the 1.x `r2dbc` module, which has not been measured.
- **Three names in testcontainers' read-back denylist were not read-backs** — and NOT because of version
  drift: the set was enumerated off `GenericContainer` and `ContainerState` while the rule covers the whole
  `org.testcontainers.containers.` package. `getContainerInfo` is ABSTRACT on `ContainerState`, and the
  package's other implementation, `ComposeServiceWaitStrategyTarget`, answers it with
  `inspectContainerCmd(id).exec()` — a live daemon round trip, in 1.7.3 through 2.0.5, **1.19.8 (the
  derivation version) included**. `getHost` / `getContainerIpAddress` reach
  `DockerClientFactory.getOrInitializeStrategy()`, which `ServiceLoader`s the docker provider strategies
  and probes the endpoint. MEASURED on a Java consumer compiled against the real testcontainers-1.19.8
  jar, library out of scope: pre-fix all three arms reported `inferred: []` and `deny Exec` /
  `deny Unknown` both exited 0, beside a `c.start()` control at exit 1; post-fix all three report `Exec`
  and `deny Exec` exits 1. **The price, stated:** `GenericContainer.getContainerInfo()` and a started
  container's `getHost()` really are field reads and are now charged `Exec`. **The residual, stated:** the
  `ContainerState` defaults that reach the inspect only *through* `getContainerInfo()` — `getContainerId`,
  `getMappedPort`, `getPortBindings`, `getBoundPortNumbers` — stay carved out, because charging
  `getMappedPort(int)` was the measured over-reach that set exists to avoid.

**Measured clean, with the versions named** (a negative with evidence, so nobody re-derives it): zt-exec
**1.4 … 1.13.0** (all 10 published); commons-exec **1.0, 1.0.1, 1.2, 1.3, 1.4.0, 1.5.0, 1.6.0** (all 7 —
the union of every non-value call target in `util.*`+`OS` across all of them is `System.getProperty`,
`System.err.println`, `printStackTrace` and three `java.io.File` path helpers); im4java **1.2.0, 1.4.0**
(both published); testcontainers' three pure enums across **twelve** versions; `scala.sys.process`'s
`stdin`/`stdout`/`stderr` and `BasicIO$` constants across **2.11.12, 2.12.20, 2.13.14, 2.13.18,
3.10.0-RC2**; ffmpeg-cli-wrapper **0.4 … 0.9.2**; dbunit's `<init>(Connection)` and
`AbstractDataType.loadClass` across **2.4.9 … 3.5.2**; commons-validator **1.4.1 … 1.11.0**;
commons-beanutils **1.9.4 … 1.11.0**; redisson **3.15.6 … 4.7.0**; commons-codec **1.11 … 1.22.1**; and
ktor's `startsWith` rules against **3.4.0 / 3.6.0**.

**A/B over 371 jars, 1,497,879 rows per arm, via `bin/corpus-ab.py`: ADDED 0 — REMOVED 0 — CHANGED 18.**
All 18 audited, not sampled: 0 lost a concrete effect, 0 had `inferred` shrink, 0 lost an `invisible`
entry — every one is a gain. All 18 are in `testcontainers-1.19.8.jar` itself. **The Exposed fix has ZERO
corpus REACH, and that is the point rather than a caveat**: a census of all 372 jars found `0` referencing
`org/jetbrains/exposed/v1` and exactly `1` referencing `org/testcontainers/containers` (testcontainers'
own jar), because the corpus pins one version per library — which is precisely the blind spot R508 names.
The compiled consumers above are the evidence.

### ⚠ SOUNDNESS R497 — `candor path` / `candor impact` answered ABOUT A FUNCTION NOBODY ASKED FOR

- **Both verbs resolved their `<fn>` argument as `equals(q)` else the FIRST `contains(q)`** — not
  segment-anchored, and no refusal when several functions matched. Measured on a scan of
  `soundness/lib/auth-2.25.60.jar`:
  `candor path ProfileCredentialsProvider.resolveCredentials Exec` printed
  *"InstanceProfileCredentialsProvider.resolveCredentials does not perform Exec (inferred: [])"* at exit 0.
  The selector matched INSIDE a longer identifier, and the function actually asked about is in the same
  report, is the only dot-anchored match, and **does** perform `Exec` — so the answer was a false NEGATIVE
  on the real question, not merely a wrong subject. `impact` carried identical code and reported
  *"0 effectful functions transitively call it"* about the same substituted name; the function asked about
  has four callers.
- **The fix is both halves.** Resolution now goes through `Query.matchTier` (exact > segment-suffix at a
  `.`/`$` boundary > substring), which `show`/`callers`/`whatif`/`fix` already used and these two never did;
  and when more than one DISTINCT name survives at the best tier the verb **refuses at exit 2 and names the
  candidates**. Anchoring alone is not enough — `path resolveCredentials Exec` has fourteen dot-anchored
  candidates on that jar and pre-fix answered a confident negative about the first of them while three
  performed the effect. Refusing alone is not enough either — it would reject a question with one right
  answer. Ambiguity is counted over distinct names, so a unioned report SET does not manufacture it.
- The asymmetry that let it survive: both verbs **already** refused at exit 2 on ZERO matches; only MANY was
  answered silently. This is the guard candor-swift grew for `path`'s EFFECT argument, on its FUNCTION
  argument. `show`/`callers`/`whatif` answer over the whole best-tier set (many widens an answer rather than
  substituting its subject) and `fix` prefers a tier match that performs the effect, so those are out of
  scope and stay as they are — the boundary was drawn by grepping every selector-taking verb in `Query.java`,
  not around the verb the defect was reported in.

### ⚠ commons-exec `EnvironmentUtils.getProcEnvironment` was charged `Env`, and that silenced a real fork

- **A carve-out added with SOUNDNESS R480 read "it is the library's own `System.getenv`". That is true of
  commons-exec 1.3 and 1.4 ONLY**, and the classifier cannot see a version. `javap -c` over the published
  1.0/1.1/1.2 jars shows `EnvironmentUtils.getProcEnvironment()` delegating to
  `DefaultProcessingEnvironment.getProcEnvironment` -> `createProcEnvironment` -> `runProcEnvCommand` ->
  `Executor.execute(...)` on the literal argv `cmd /c set` (Windows) or `/bin/env` / `/usr/bin/env` / `env`
  (Unix). 1.3 gutted those two methods to `return null`.
- **Proven on a consumer compiled against the real commons-exec 1.2 jar**, scanned with the library out of
  scope — the shape the rule exists for. Pre-fix the caller reported `inferred: ["Env"]`, no `Unknown`, no
  `unknownWhy`, and `deny Exec`, `deny Unknown`, `deny Exec Unknown` and a scoped `deny Exec <scope>` **all
  exited 0** over a call that forks a child. The control in the same report — the identical capability one
  owner over, which the carve-out did not cover — was charged `Exec` and gated at exit 1.
- The member now falls through to the package's `Exec`. The price is stated rather than hidden: on 1.3/1.4
  this is an OVER-charge, and because `Classifier.classify` returns one effect the `Env` read is no longer
  charged for an unscanned dependency. That is the loud direction, and it is what R480's own admission test
  ("the whole type is charged with the PROVEN-PURE surface carved out") requires — this member is not proven
  pure, it is proven impure in three published releases.
- **SOUNDNESS R499 is refuted by the same evidence.** That row proposed carving
  `DefaultProcessingEnvironment` out of the package rule by name; on 1.0/1.1/1.2 that class is the one that
  forks, so the carve-out would have installed this defect one class over. Both classes are now pinned.
- A/B over 371 of the 372 jars in `soundness/lib` (1,497,880 rows, wide key, `bin/corpus-ab.py`):
  **ADDED 0, REMOVED 0, CHANGED 0**, with an instrumented REACH probe recording **0 hits across the real
  corpus** — not one of those jars references `org.apache.commons.exec`. This A/B is **SAFETY-ONLY** and is
  recorded as such; the evidence for the change is the compiled 1.2 consumer, not the corpus. (With that
  consumer added as a 373rd entry the same run reports REACH 1 hit / 1 entry and CHANGED 1, ADDED 0,
  REMOVED 0 — the single row the change is about.)


### ⚠ ⟨0.39⟩ THE CHAINED-DISPATCH UNION — a consumer now carries the effects of every implementer visible to it

- **SOUNDNESS R475, SPEC §4 ⟨0.39⟩, conformance PART 92. candor-java is the SECOND engine to port this rung
  and the family's reference engine, so this is the shape candor-ts and candor-swift copy.** The defect is a
  TOGGLE running the wrong way: a library whose public abstraction has ZERO local implementers gave a
  chained consumer a disclosed `Unknown`; adding ONE PURE implementer to that library SILENTLY CERTIFIED
  the consumer pure. **Adding a pure implementation to a library removed a disclosure from every consumer of
  it** — the ⟨0.21⟩ cardinal sin by a route no single scan can see, because nothing is wrong with either
  package on its own and the loss exists only in the join. Measured live on ratatui: `ratatui-core`'s
  `Terminal::size` dispatches `Backend::size` over its sole local implementer `TestBackend` (pure),
  `ratatui-crossterm`'s `CrosstermBackend::size` performs IPC, and an app chained onto both reported that
  function ABSENT with `deny Ipc` and `pure` over it BOTH exiting 0. PART 92's `c1_foreign_effectful` xfail
  for java is retired in the same change, which is what that table exists to notice.
- **Three obligations, and no two are separable** — the effectful implementer lives in a THIRD package,
  neither the dispatching dependency nor the consumer, so any subset misses the measured instance:
  1. **`dispatchesOn`** — the producer names the abstraction member a row dispatches on, and **even when
     the row is otherwise PURE**. That is the deliberate exception to §2 rule 3's "reports omit pure
     functions": the row's ABSENCE was the purity claim that deleted the disclosure. Seeded at the
     bounded-CHA dispatch site regardless of how many implementers are visible — the toggle runs between
     zero and one, so a field recorded only on the indeterminate branch would be absent in exactly the arm
     that needs it — and restricted to PUBLIC abstractions, because a package-private one cannot acquire a
     foreign implementer and so cannot host the toggle at all.
  2. **A package implementing a FOREIGN abstraction publishes its `interfaceUnion` entry keyed under the
     OWNING package** (`iface/backend/Backend.size()I`), not under its own. **The key takes no new spelling
     rule and, on the JVM, costs nothing at all**: an entry hash is already fully qualified in the owning
     package's namespace — the ⟨0.23⟩ `typeSurface` rule — so the consumer resolves it through the ORDINARY
     `crossDeps` index with no prefixing convention and no special case. (candor-scan spells the member in
     the producing crate's namespace and has the consumer form `crate#member`; same property, different
     arithmetic.)
  3. **The consumer unions per key** — its own visible implementers (which join as ordinary call EDGES, so
     their effects flow through the same fixpoint every other local call uses) plus every chained entry
     carrying the key. `DepFn#unionWith`, the family's entry-collision union, is what combines the
     contributors; this adds a contributor, not a resolution rule.
- **⚠ THE "TRANSITIVELY" IN OBLIGATION 1 IS SATISFIED AT THE JOIN, NOT ON THE WIRE — measured, and
  reported against the clause.** §4 says the member must be named on a row transitively, and the literal
  wire reading of that is what candor-scan ships: the member SETS unioned up the producer's call graph.
  On the JVM that is unaffordable and not by a small margin, because interfaces are how this platform
  dispatches, so the closure is DENSE where `hosts`/`paths` are sparse:
  - avro-1.11.3 — 852 member strings became **157,562**, and the report **1.2 MB → 13.0 MB** (an 11×
    report against the +16% one it ships with); spring-core-6.1.10 **3.2 MB → 18.4 MB**.
  - jooq-3.19.10 — 9,483 union entries over 37,420 rows — **could not be SERIALISED at all**, dying inside
    Gson with 8 GB of heap after four minutes, where the same tree takes 5.6 s. Five more of the 372 corpus
    jars timed out past 600 s and two more died the same way. **A rung that crashes the reference engine on
    2% of a real corpus is not shipped and then explained.**

  So the wire carries each unit's DIRECT members and the CONSUMER takes the closure — which is exactly the
  trade this engine already made for `unknownWhy` one field over (`unknownWhy` is direct by contract and
  `Candor.depTransitiveWhy` walks the dependency's own published `calls` graph). The property §4 requires
  is unchanged: a caller that never spells the dispatch still reaches the member. Two consequences, both
  load-bearing:
  - **`calls` now includes a callee that REACHES a dispatch, effect-free or not.** It used to carry
    effectful callees only, and a pure intermediary is precisely the shape R475 is about — omitted, it
    breaks the walk one hop short of the row the consumer joins. Bounded by the same reach set that decides
    emission, so `calls` never names a unit the report omits.
  - **A chained entry whose only content is `calls` is admitted as a WALK-ONLY hop.** `inferred` is
    transitive, so a pure entry cannot have an effectful callee, which makes "pure with a non-empty
    `calls`" exactly a hop and nothing else. It is deliberately NOT a hit: the untyped-receiver disclosure
    still fires over it, because a rung that adds disclosure must not withdraw one on the way past.

  jooq after the change: **6.3 s, 34 MB**, against 5.6 s / 31 MB for the same tree with the old opt-in
  flag. **candor-scan publishes the transitive form and has not hit this** — its crates are smaller and its
  traits sparser — so the divergence is reported for the clause to settle rather than hidden here.
- **`interfaceUnion` IS NO LONGER GATED.** It rode behind `CANDOR_WORKSPACE_CHAIN` while §2's ⟨0.23⟩
  paragraph read "gated/opt-in until a floor rung pins it"; §4 ⟨0.39⟩ is that rung, the entry is REQUIRED
  and its absence a non-conformance — and the gate is not incidental to the defect, it is WHY the
  silent-purity toggle survived in DEFAULT scans. The environment variable is retired (it is now read by
  nothing); a test proves a default subprocess scan with it UNSET publishes the entry.
- **⚠ ONE KNOWN DIVERGENCE IS NO LONGER OPT-IN, and it is named rather than discovered later.** The ⟨0.23⟩
  merge arm widens a REAL entry that already claims an interface member's hash (an effectful `default`
  method, an abstract class's concrete member) and leaves it UNMARKED, deliberately — it is an analysed
  unit counted in ⟨0.21⟩ `analyzed`, and marking it would make a consumer subtract it twice. That breaks
  §3.1's byte-equality between `scan --policy` and `gate --report` on such a program, in the FABRICATION
  direction (an extra violation ROW, never a missing one), and it is `BACKLOG.md`'s "A MERGED
  `interfaceUnion` entry still breaks §3.1 byte-equality — needs a format rung". Nothing about it changed
  except its reachability: it needed `CANDOR_WORKSPACE_CHAIN` before and is now default. The remedy is the
  wire rung that entry already specifies (a `unionWidened` state distinct from `interfaceUnion`), which is
  cross-engine and therefore a spec item, not a local patch — so the BACKLOG entry is updated rather than
  the arm changed. Measured scale: 31 merges over jooq-3.19.10's 37,420 rows, 0 over candor-java's own tree.
- **A MISS ADDS NOTHING.** An engine that hedged on "a dispatch occurred" rather than on "an implementer is
  invisible" would charge every consumer of every dispatching library for effects nobody implements — the
  fabrication direction §4 forbids, and PART 92's `c3_pure_only` control.
- **AND THE FIX MUST NOT DELETE A DISCLOSURE OF ITS OWN: a foreign union entry is NOT coverage of the
  package it names.** `depCoveredPkgs` is the single authority that turns a report's SILENCE into a purity
  claim, so reading `effimpl`'s `iface/backend/Backend.size()I` as "iface.backend was analyzed" would
  withdraw `invisible: [iface.backend]` from every call into it — R475's own shape, manufactured by R475's
  own fix. Withheld, along with `depChainedPkgs`, with a NEAR-MISS control: the same document with the
  `interfaceUnion` marker removed DOES grant coverage and DOES lose the disclosure, so the arm discriminates.
  The marker is read fail-CLOSED on shape as well as value — anything that is not literally `false` (or
  absent) withholds the grant, because every default on that route is the permissive one and ⟨0.32⟩ already
  measured `"interfaceUnion": "true"` taking a gate from exit 1 to exit 0 one reader over. This engine is
  the one where a coverage grant ALREADY silently certified unmodelled members (R492/R493); there is no
  third way to earn one.
- **The FOREIGN arm is bounded by the κ frontier, and that bound is a NARROWING rather than a grant.**
  `java/lang/Runnable.run()V` is a foreign abstraction nearly every jar implements: a union published under
  it would charge one library's effectful `Runnable` onto every `r.run()` in every consumer. candor-scan
  refuses the same shape with a manifest ("the owner must be a DECLARED dependency, never `std`") that a
  classes-directory scan does not have, and `Candor.kappaCovers` is the JVM's nearest statement of "a
  namespace this engine models rather than analyses". What it costs is an abstraction owned by a MODELLED
  framework — consumers there keep reading exactly what they read before this rung, so the narrowing
  deletes no disclosure, only declines to add one. **The SIZE of that suppressed population is NOT
  measured, and is written down as an assumption rather than a finding**: closing it needs a producer-side
  census of κ-owned abstractions with effectful project implementers, which this change did not run.
- **`dispatchesOn` is recorded for a FOREIGN abstraction too, because scoping it to LOCAL ones left a
  MEASURED silence one package further out.** Four packages — `iface.backend.Backend` ·
  `middle.Mid.mid(Backend)` · `effimpl.Crossterm` · an app chained onto all three: `middle` owns no
  abstraction, so it named no member, `mid` was ABSENT from its report and so was the app's caller. Nothing
  else covered it — the untyped-receiver disclosure's fifth conjunct ("the dep demonstrably holds an
  effectful body with this signature") is FALSE while `iface`'s own implementers are all pure, and
  `iface.backend` is chained so the κ ledger is correctly silent. The key is the dependency's own and is
  already fully qualified, so naming it invents nothing. Bounded to INVOKEINTERFACE (the bytecode then
  PROVES the static owner is a declaration rather than a body — conjunct 1 of the untyped-receiver rung,
  whose named residual for an abstract dep CLASS this inherits rather than duplicating) and to owners
  outside the κ frontier, symmetrically with the union entries the key resolves against. **candor-scan's
  port has the same hole** (its `dispatch_sites` records local trait dispatch only) — reported, not fixed
  here.
- **Two behaviour changes that follow from un-gating ⟨0.23⟩, both in the disclosure-increasing direction,
  both re-pinned rather than smoothed over:**
  - A chained consumer whose dispatch the dependency CAN answer now resolves it PRECISELY instead of hedging
    — `['Unknown']` → `['Env']` on `CrossScanBoundaryTest`'s untyped-receiver fixture, which is §2's stated
    effect for the rung. The untyped-cross-package-receiver disclosure (half 1) is still the answer where no
    union can be published, and that branch now has its own fixture in both files rather than being reached
    by accident of the old default.
  - On a §2.1-DISTRUSTED (stale) chain the Unknown's REASON CLASS moves from `dispatch:<owner>.<member>` to
    `dep-stale:<pkg>`, because the consumer now joins an entry instead of failing to form a key. Both project
    to `unresolved`, so bare `deny Unknown` and `deny E Unknown[unresolved]` are unmoved; a
    `deny E Unknown[dispatch]` over a stale chain now reads `unresolved`. Dropping the stale synthetic entry
    to restore the old spelling was considered and REFUSED: half 1's disclosure is a five-conjunct
    conjunction, so on any shape failing one of them the Unknown would not come back at all and the consumer
    would read PURE. A reason class is worth less than an effect.
- **The whole-program refresh digest folds in the dependency's `dispatchesOn` too** (`depDispatchByFn`),
  beside `depCallsByFn` and `depWhyByFn` and for the same reason (SOUNDNESS R151/R163): a dependency that
  keeps its key and gains a dispatched member is a dependency that gains an EFFECT at the consumer, and a
  cache primed before it would replay the older answer. The reflective field tests caught this, which is
  what they are for.
- **Cache format `candor-refresh-1` → `-2`.** The per-class delta now carries `dispatchDirect`; a delta
  written by the pre-rung build has no such key, so replaying it republishes the pre-rung report — and the
  dispatching row is not merely missing a field, it is ABSENT from `functions`, which is a purity claim. The
  engine-build check does not cover it (a build that keeps its version while gaining an accumulator is
  exactly this case). **The un-bumped case is EXECUTED, not reasoned about**: the same stripped delta under
  the current file name reproduces the silence, which is what makes the bump load-bearing rather than
  claimed.

- **A/B, PRODUCER SIDE — 371 of 372 corpus jars, 1,215,638 pre rows against 1,497,879 post:
  `ADDED 282,241 · REMOVED 0 · CHANGED 330,163`** (wide key and wide value, `bin/corpus-ab.py`, `--key unit`;
  on `inferred` alone CHANGED 3,947). One jar excluded and named: `grpc-context-1.64.0.jar`, which the PRE
  arm cannot scan either. **The removals are the claim under test, and there are none.**
  - **What the additions ARE**, because "282k new rows" is not a finding until it is bucketed by mechanism:
    239,485 synthetic `interfaceUnion` entries (⟨0.23⟩, previously behind the flag), 25,778 PURE rows whose
    only content is `dispatchesOn` (obligation 1, the rows whose ABSENCE was the defect), 16,934 pure rows
    that are WALK HOPS — **every one of them carries `calls`**, checked, which is what makes them hops and
    not noise — and 44 effectful rows.
  - **The withdrawal audit is over ALL 330,163 changed rows, not a sample.** Zero lost `inferred`,
    `invisible`, `incomplete`, `unknownWhy`, `netClass`, `declared`, `undeclared`, `hosts`, `cmds`,
    `paths`, `tables` or `calls`, and zero went `unresolved` true → false. **51 rows lost `fs`**, all of
    them merged interface/abstract declarations, and that is `mergeUnionInto`'s documented FAIL-CLOSED
    rule rather than a loss: `fs` means "the access kind, known AND complete", so once another implementer
    contributes `Fs` the body's own kinds stop being the whole story and the field is dropped rather than
    half-published — an `allow Fs read` gate gets STRICTER, never looser. Two of the 51 also gained an
    effect; the other 49 kept their effect set exactly.

- **A/B, CONSUMER SIDE — the join, which is where this rung can LOSE a row.** 74 corpus jars scanned with
  their FAMILY SIBLINGS' reports chained (the packages sharing their first two segments — a real dependency
  chain rather than "chain everything", and the family map is derived ONCE from the PRE arm so both arms
  chain an identical package set). 280,523 pre rows against 321,390 post:
  `ADDED 40,867 · REMOVED 0 · CHANGED 88,696`, with `inferred` CHANGED 8,768 and **8,764 rows GAINING an
  effect**.
  - **ZERO rows lost a CONCRETE effect.** 79 lost `Unknown` — and every one is a hedge traded for an
    ANSWER: 75 gained a concrete effect in the same row, and the other 4 already carried it, the hedge
    going because the dispatch key is now answered by a chained union entry. That is §2's stated effect for
    ⟨0.23⟩ ("Unknown → the precise union"), not a withdrawal.
  - Zero lost `invisible`, `incomplete`, `netClass`, `hosts`, `cmds`, `paths`, `tables` or `calls`; 18 lost
    `fs` by the same fail-closed rule as the producer side.
  - **466 rows (0.14%) keep `Unknown` but lose every dispatch-CLASS reason**, because the dispatch that
    produced it is now resolved while an Unknown from elsewhere remains — 21,834 rows kept one. Bare
    `deny Unknown` and `deny E Unknown[unresolved]` are unmoved; a `deny E Unknown[dispatch]` scoped at one
    of those rows stops biting, and it stops biting because the class stopped being TRUE. Same mechanism as
    the §2.1-distrusted arm above, and recorded with its number rather than left to be found.
- **⚠ THE CONFORMANCE DISPATCH-FRONTIER DIFFERENTIAL WENT RED, AND HALF THE FIX IS NOT THIS ENGINE'S.**
  `callers --include-unknown` keys its frontier on `dispatch:OWNER.M`, and an un-gated synthetic union
  entry carries exactly that by design (a BROAD union is disclosed indeterminacy, never silence) — so
  `possibleViaUnknownDispatch` came back as `[fr.Base.op, fr.Dispatcher.run]`, the DECLARATION beside the
  dispatcher, on every consumer reading java's report. A bodiless declaration cannot call anything, so this
  is the fabrication direction and the same ruling `Policy` already applies one verb over: **candor-java's
  `callers` now skips `interfaceUnion: true` entries as frontier sources.** The reach is not lost — every
  implementer is reported under its own entry and the real dispatcher on its own merits. **candor-scan's
  and candor-ts's `callers` need the identical one-line filter**, which is reported rather than patched
  from here.

### ⚠ Fixed

- **R496 — a member classified to a WEAKER effect than it performs emits no disclosure at all, and
  `DefaultCredentialsProvider.create().resolveCredentials()` is the most common AWS credentials call
  there is.** It answered `Env`. What it resolves is the DEFAULT CHAIN, and `javap -c` of
  auth-2.25.60 gives the reach: a profile carrying `credential_process` builds a
  `ProcessCredentialsProvider` and **forks** (R494's fix, one class over), the chain reads
  `~/.aws/credentials` (`Files.newInputStream`), and the container/IMDS arms and `role_arn`/`sso_*`
  reach the network. MEASURED on a consumer compiled against the real jars: `inferred: ['Env']`,
  `invisible: null`, `unresolved: false` — **nothing to notice** — and `deny Exec`, `deny Fs`,
  `deny Net` and `deny Exec Unknown` ALL exited **0**, with a `ProcessBuilder` control on the same
  tree exiting 1. Now `Env+Fs+Net+Exec`, co-emitted at the call site the way `Llm` co-emits `Net`,
  because `Classifier.classify` returns ONE effect and the chain performs four.
  - **Two spellings the fix had to cover, both read off real consumer bytecode with `javap -c`.** The
    INTERFACE — `AwsCredentialsProvider p = DefaultCredentialsProvider.create()` — emits
    `invokeinterface` on the interface owner, which is exactly what the MongoDB driver's MONGODB-AWS
    authenticator does (`AwsSdkV2CredentialSupplier`), so naming only the concrete classes would have
    missed a real third-party path. And `resolveIdentity(ResolveIdentityRequest)`, the v2 SDK's own
    default method whose whole body is `invokeinterface resolveCredentials()`, was **SILENT**: κ named
    no rule, the package is κ-covered, and the consumer reported `0 functions reach effects` with
    `coverage: null` — a ⟨0.21⟩ purity claim over the whole credential chain, with `deny Exec`,
    `deny Net` and `deny Unknown` all exiting 0.
  - **What must NOT move, asserted:** the LEAF providers keep exactly what they had — Environment /
    SystemProperty / Static / Anonymous stay `Env` (exact-equality control), Instance / Container /
    Http stay `Net`, Process stays `Exec`. The rule is an EXACT owner list, not a prefix.
  - **One candidate REFUSED on evidence:** the census also reported `Exec` for
    `WebIdentityTokenFileCredentialsProvider`; `javap -c` shows it delegating to a single STS-backed
    factory and to nothing that forks, so its `Exec` was CHA smear over the interface call. It gets
    `Env+Fs+Net` and a test asserting the absence.
  - A/B over **371 jars / 1,215,638 rows: ADDED 0, REMOVED 0, CHANGED 2,820** (1,708 on `inferred`),
    in three jars — mongodb-driver-core 2,771, auth 44, spring-vault-core 5. Every changed row only
    GAINED values (no effect and no disclosure field lost anywhere), and **every row that gained
    Exec/Fs/Net already carried `Env`**: the reach was already established and disclosed, only the
    label was wrong.

- **R486 / R487 — the same class one owner over, and under a κ-COVERED prefix, where the under-report is
  SILENT rather than disclosed.** [R480] below fixed the third-party subprocess builders; a sweep of the
  rest of the classifier's `Exec` surface found three more verb-allowlists on payload-carrying owners, two
  of them in packages that `Rules.KAPPA_COVERED_PREFIXES` declares covered.
  **That list is a second, independent way to lose a call, and it converts a disclosed under-report into a
  silent one:** R480's four packages floored to `invisible: [<package>]` plus the coverage advisory — the
  honest floor — while a floored call into `scala.*` or `org.codehaus.groovy.*` is not ledgered at all.
  No `invisible`, no advisory, `coverage: null`, and under ⟨0.21⟩ the arm-only method is **absent from
  `functions` entirely**, which is a certified purity claim.
  - **R486 `scala.sys.process` — CARDINAL SIN.** The rule was prefix-scoped but VERB-GATED (`run` /
    `$bang*` / `lazyLines*` / `lineStream*`), so the launch verbs were charged and
    `scala.sys.process.Process$.apply(String)` — the constructor that carries the program — was not, along
    with the implicit conversions `stringToProcess`/`stringSeqToProcess` (what `"ls".!` compiles through)
    and every composer (`#|`, `#&&`, `#||`, `###`, `#>`, `#<`). MEASURED END-TO-END AGAINST REAL SCALAC
    3.8.4 OUTPUT, not a stub, pre-fix at `1e98b2d`: six arm-only methods, `coverage: null`, no `invisible`,
    and `deny Exec`, `deny Unknown`, `deny Exec`+`deny Unknown` and `allow Exec git` ALL exiting **0**.
    Calibrated on the same tree — adding `Process("id").!` turns `deny Exec` red — so the exit 0 is an
    under-report, not a broken scan. Now the whole package with a named pure denylist.
  - **Groovy's `ProcessGroovyMethods` — CARDINAL SIN, found by the same sweep (no row filed yet).** The
    rule was `method.startsWith("execute")`. Every other member takes a live `java.lang.Process` and reads,
    FEEDS, waits on or kills it: `getText`/`getIn`/`getOut`/`getErr`, `leftShift` (`proc << input` — the
    payload carrier), `consumeProcessOutput`/`waitForProcessOutput`/`consumeProcess*Stream`,
    `waitForOrKill`, `closeStreams`, `pipeTo`/`or`. Under `@CompileStatic` each is a direct static call on
    this owner. Measured on a consumer compiled against groovy-4.0.22: six of seven methods ABSENT from the
    report pre-fix with `coverage: null`; all seven `Exec` after. Now whole-type.
  - **R487 `net.bramp.ffmpeg` — disclosed, and a gate bypass.** One-verb allowlist (`*.run`), so
    `FFmpegBuilder.setInput`/`addOutput`/`addExtraArgs`/`build` and `FFmpegExecutor.createJob` were
    uncharged. **The sweep found more than the row did:** `FFprobe.probe(path)`, `FFcommon.version()`,
    `FFmpeg.codecs()/formats()/pixelFormats()/isFFmpeg()` and `FFcommon.path(List)` all FORK the binary and
    none is named `run` — and `javap -c` shows `FFmpeg.<init>(String,ProcessFunction)` ends in
    `invokevirtual version()`, so even `new FFmpeg(path)` forks, which only a whole-TYPE rule catches.
    Measured pre-fix on a consumer compiled against the REAL ffmpeg-0.8.0.jar: thirteen methods
    `inferred: []` and `deny Exec` / `deny Unknown` / `allow Exec ffmpeg` all exiting **0**.
    Deliberately NOT whole-package — unlike commons-exec, `net.bramp.ffmpeg` is mixed (half of it is a
    media-metadata model that performs nothing), so the rule names the payload carriers and launchers:
    the whole `builder` and `job` packages, `FFcommon`/`FFmpeg`/`FFprobe`/`FFmpegExecutor`/
    `ProcessFunction`/`RunProcessFunction`, and `io.ProcessUtils`. Six closed pure enums / argv-fragment
    value types inside those two packages are carved out by name after enumerating them with `javap`.
  - **Precision gain from the same sweep: Scala's environment reads.** `sys.env` and
    `scala.util.Properties.envOrElse/envOrNone/envOrSome`/`jdkHome` are Scala's spelling of
    `System.getenv` (verified with `javap -c`: each body is `invokestatic java/lang/System.getenv`) and
    were silent for the same reason — unclassified under a κ-covered prefix. Now `Env`. The JVM PROPERTY
    namespace (`props`, `scalaPropOrElse`) is deliberately still not `Env`.
  - **A/B, 324 real third-party jars, `bin/corpus-ab.py`, `PRE`=`1e98b2d`:**
    `ADDED 127  REMOVED 0  CHANGED 1059` on the wide key (`ADDED 127  REMOVED 0  CHANGED 612` on
    `inferred` alone), REACH **1439 hits across 3 entries** (scala-library 842, ffmpeg 487, groovy 110).
    `grpc-context-1.64.0.jar` is excluded and named: its PRE arm already exits 2. Every added and changed
    row falls inside exactly those three jars; the other 321 are byte-identical. REMOVED is 0, and the
    full audit of all 1059 changed rows — not a sample — finds **zero** effect-bearing losses:
    `inferred`, `direct`, `incomplete`, `invisible`, `unknownWhy`, `netClass`, `calls` and `paths` only
    ever GAIN. The only two loss buckets are the §5 conformance axis moving the right way — 18 rows leave
    `undeclared` because the class's field types can now supply `Exec`, and 12 leave `overdeclared`
    because a method of that class now performs it (checked per CLASS, since both are class-level
    properties). Of the 127 added rows, 118 carry `Exec` and 9 are genuinely pure members newly LISTED for
    §5 conformance because their class's envelope now carries `Exec`.
  - The **consumer-side** over-charge control is separate: a 13-method consumer compiled against the real
    ffmpeg-0.8.0.jar charges 8 (five arming methods plus the three forks that read like accessors) and
    leaves 5 pure — `FFmpegProbeResult.getFormat().duration`, `MetadataSpecifier.stream(1).spec()`,
    `FFmpegBuilder.Verbosity.QUIET.toString()`, `FFmpegJob.getState()` and `FFmpegUtils.toTimecode()`.
    REVERT TEST: reverting `Classifier.java` alone turns 5 of the 7 new tests red; the two that stay green
    are the absence-shaped over-charge controls, which by construction cannot discriminate the fix from
    its absence.

- **R480 — the whole-type-plus-denylist fix for `java.lang.ProcessBuilder` was never generalised to the
  THIRD-PARTY subprocess builders**, which stayed on the verb allowlist that rule's own comment records as
  MEASURED to under-report. Four payload-carrying libraries, of which two were absent from the classifier
  entirely: zt-exec `ProcessExecutor` (only `execute`/`executeNoTimeout`/`start` were charged), Apache
  commons-exec (only `DefaultExecutor.execute`; **`CommandLine`, which carries the executable and the
  argv, was not modelled at all**), testcontainers `GenericContainer` (only `start`/`execInContainer`) and
  im4java (only `*Cmd.run`; **`IMOperation`/`ImageCommand` not modelled at all**). The program-setting
  verbs `.commandSplit`, `.withCommand`, `.addArgument` and `.addImage` were named NOWHERE in
  `Classifier.java`; `.command` and `.parse` were named, but for unrelated owners
  (`ProcessHandle$Info.command` is an `Env` rule), so an owner-blind grep reported them covered.
  MEASURED pre-fix at `5440749` against stubs whose signatures were read off the real jars with `javap`
  (zt-exec 1.12, commons-exec 1.4.0, testcontainers 1.19.8, im4java 1.4.0): thirteen arm-only methods,
  every one `inferred: []`, and `deny Exec`, `deny Unknown`, `deny Exec Unknown` and `allow Exec git` all
  exiting **0** — including `arm(String[] argv) { return new ProcessExecutor().command(argv); }`, which
  assembles a fully-armed invocation from caller-supplied argv and hands it back. The java-specific shape
  is the **empty constructor**: `new ProcessExecutor()` names no program, so charging construction (what
  candor-rust does for `std::process::Command::new`) cannot catch it and only the config verb can.
  `Classifier.java`'s own line — *"The setX config setters stay pure (verb-gated)"* — is what kept this
  alive: it read as CONSIDERED, so nobody measured it against the doctrine 900 lines above that
  contradicts it. That sentence is now deleted and replaced by the measurement.
  Each of the four is now WHOLE-TYPE (three of them whole-PACKAGE, which also closes the library-subclass
  spelling: a call on `PostgreSQLContainer` or `DaemonExecutor` emits THAT owner, and the supertype walk
  that rescues a project subclass cannot see an unscanned library one) with the proven-pure surface carved
  out as a named DENYLIST — never the reverse, because a wrong carve-out over-charges loudly and a
  forgotten allowlist entry under-reports silently. Precision gains found by the same sweep:
  `commons-exec`'s `EnvironmentUtils.getProcEnvironment()` (the library's own `System.getenv`) is `Env`,
  and reading a child's captured output (`Container.ExecResult.getStdout`, `OutputFrame.getUtf8String`,
  im4java's output consumers) is `Exec` — the same capability `Process.getInputStream()` is charged for.
  **A/B, 325 real third-party jars + zt-exec 1.12, `bin/corpus-ab.py`, `PRE`=5440749:**
  `ADDED 191  REMOVED 0  CHANGED 614` on the wide key (`ADDED 191  REMOVED 0  CHANGED 256` on `inferred`
  alone), REACH **1500 hits across 4 entries** — and every added and changed row falls inside exactly
  those four jars; the other 321 are byte-identical. REMOVED is 0, and the full audit of the 614 changed
  rows finds no effect-bearing field losing anything but `Unknown`: 26 rows go `Unknown` → `Exec`
  (precision, and every one of them carries `Exec` afterwards), and 39 `undeclared` + 1 `overdeclared`
  rows move `Exec` into `declared` because the class's field types can now supply it.
  The **consumer-side** over-charge control is separate and is what shaped the rule: a 17-method consumer
  compiled against the REAL testcontainers/commons-exec/im4java jars charges 6 new methods, every one a
  genuine capability (arming a `CommandLine`, arming a container, a destroy-capable `ExecuteWatchdog`,
  two child-output reads, arming an `IMOperation`) and leaves 11 pure. Two over-charges that only that
  control could see were removed before shipping: `container.getMappedPort(6379)` — descriptor-gating the
  carve-outs the way `ProcessBuilder` does would have charged the pure port read in essentially every
  testcontainers test — and `InternetProtocol.TCP.toDockerNotation()`, one of three closed pure enums in
  that package (`BindMode`, `InternetProtocol`, `SelinuxContext`) now carved out by name.

- **R477 — R464 read the program out of the ARGUMENTS and never looked at the RECEIVER.**
  `execCallCouldNameAProgram` answers "no" for a call with no arguments, on the ground that such a call
  cannot name a command. That is true of `p.waitFor()` and false of `b.start()`: a `ProcessBuilder` **is**
  the program. Measured on `fd4199c` (R464's own commit), one variable — the benign sibling literal:
  `f(ProcessBuilder b) { new ProcessBuilder("git").start(); b.start(); }` reported `cmds:["git"]`,
  `incomplete` **absent**, and `allow Exec git` **exited 0** over a caller-supplied spawn. Delete the
  benign line and the same function exits 1; `deny Exec` exits 1 on both, so the gate could fail. This is
  R464's class at the other operand position, exactly as R414 was R409's — and the rust twin (R460) had
  already closed the receiver form, so the family shipped one engine right and one wrong until
  conformance PART 91's `e2recv` arm said so on its first execution.
  The locator is now read from the **descriptor**, the same move `fsLocatorDetermined` makes for `Fs`: an
  `Exec` call's receiver could be carrying the program unless it is a handle to a process that is
  **already running** (`EXEC_LAUNCHED_HANDLE_TYPES` — `Process`, `ProcessHandle`), whose program was named
  wherever that handle was produced. A **denylist**, not a second owner list: a third-party spawner nobody
  listed — testcontainers' `GenericContainer.start()`, scala's `AbstractBuilder.run(Z)`, whose only
  argument is a boolean and which therefore reads as argument-less to R464's rule — discloses instead of
  going silent. Census over 242 real jars: 882 `Exec` call sites, 380 argument-less instance calls,
  splitting 367 already-running handle verbs (carved out) against 13 program-carrying receivers.
  Determinedness comes from the receiver's own provenance — a new `ProvValue.allocChain`, "built by THIS
  method", which survives a store/load **and a self-returning builder step**, so
  `new ProcessBuilder("git").start()`, `pb = new ProcessBuilder("git"); pb.start();` and
  `new ProcessBuilder("git").redirectErrorStream(true).start()` all still certify. The chained form is not
  a theoretical arm: the first cut read `newType` alone and reddened R464's own over-charge control
  (`ctlRedirectErrorStream`) on the first `./gradlew test`, before any corpus run.
  Priced with `bin/corpus-ab.py` over 236 real jars / 715,774 rows per arm: **31 changed, 0 added, 0
  removed**; the only field that moved on any row was `incomplete`, every one gained it, none lost one,
  and `inferred` changed on 0 rows. REACH 135 markings across 29 entries (`CANDOR_MASK_DEBUG=1`, marker
  `R477MASK`), so the branch demonstrably ran; the gap between 135 and 31 is markings landing on functions
  R464's argument rule already marked, checked entry by entry rather than assumed. **0 of the 31 rows were
  certifiable before and are not now** — every one had `cmds: None` and so already failed closed on the
  empty-`cmds` branch, which is the honest statement of this fix's cost on that corpus: added disclosure,
  no gate verdict moved.
  Stated rather than left to be found: a builder BUILT here whose program-setting verb the classifier does
  not charge `Exec` at all still slips past both branches — `new ProcessExecutor().command(userCmd)
  .execute()` (zt-exec) and `new GenericContainer(img).withCommand(userCmd).start()` (testcontainers) each
  exit 0 beside a benign literal, before **and** after this fix, and exit 1 with the sibling removed.

- **R464 — the `Exec` masking guard was the last owner-list one, and every other `Exec` owner walked
  past it.** The guard fired on exactly two owners — `ProcessBuilder.<init>` and `Runtime.exec` — while
  the classifier charges `Exec` on `System.load`/`loadLibrary` and their `Runtime` twins, on
  `Desktop.browse`/`open`, and on a dozen third-party launchers. Measured, one variable: beside a benign
  `new ProcessBuilder("git","status")`, `System.load(argv[0])` reported `cmds:["git"]` with `incomplete`
  **absent** and `allow Exec git` **exited 0** over a caller-chosen native library. Six spellings exited
  0; `deny Exec` exited 1 on each, so the gate could fail. R409 recorded "Net, Exec and Db are all
  CAUGHT" — a verdict taken on the two owners inside the guard, which is an audit boundary drawn around
  its own trigger.
  The rule is now the **Net general rule stated for `Exec`**: a call that contributes no visible command
  leaves the `cmds` surface incomplete, with `capturedCmdHere` the exact counterpart of
  `capturedHostHere`. The carve-out is a **denylist** of operand types that provably cannot be a
  program (primitives by SORT, plus `TimeUnit` and `ProcessBuilder$Redirect`), derived from a census of
  all 693 `Exec` call sites in 324 real jars — so an `Exec` owner added to the classifier tomorrow is
  disclosed without anyone remembering to add it here.
  Priced over 324 jars / 1,181,397 rows: **1,995 changed, 0 added, 0 removed**, the only field that
  moved on any row was `incomplete`, every one gained it, none lost one, and `inferred` changed on 0
  rows. REACH 273 markings across 40 entries. The `java.io.File` operand position is the one ambiguity
  (`Desktop.open(File)` launches its File; `pb.directory(File)` does not) and it is kept marked, the
  fail-closed side: 3 rows in the whole corpus change for that reason alone, and all three —
  `MongoCryptHelper.startProcess(ProcessBuilder)`, `ProcessCreation.$anonfun$apply$1`,
  `ProcessExecutor.directory` — take the builder or its configuration as a **parameter**, so the command
  genuinely is caller-supplied.

- **R465 — R433's stated residual, and it was wider than the sentence that stated it.** R433 gated the
  String-locator rule on the call shape (`INVOKESTATIC` or `<init>`) and named what that left open:
  *"`Class.getResourceAsStream(String)` is an instance call that DOES establish"*. Measured: that exits
  0 beside a benign literal — **and so does `ClassLoader.getResourceAsStream(argv[0])`**, the instance
  spelling of the very class whose static sibling the same sentence cited as covered. The residual was
  recorded with one name and had two.
  The receiver-kind test is the authority the branch already asks: `PATH_CTOR_OWNERS` is this engine's
  statement of which types are *constructed from a path*, which is exactly what makes a later instance
  call a use-verb. A denylist, so a receiver type nobody listed discloses rather than going silent.
  Census of all 1,138 instance `Fs` calls with a leading String over 324 jars: 452 are use-verbs on a
  `PATH_CTOR_OWNERS` receiver and are carved out (`FileWriter.write` 449); the other 686 fixed no path
  and now disclose. Priced with R464 in one A/B: **41,509 changed, 0 added, 0 removed**, all gaining
  `incomplete` (39,514 `Fs`, 1,995 `Exec`), `inferred` unchanged. Only **677** rows were certifiable
  before and are not now — 21 under `allow Fs`, 656 under `allow Exec`, the largest being JNA, whose
  benign `/sbin/ldconfig -p` literal was certifying `Native.load` of a caller-chosen library.

- **R516 — R435's OWN class recurred in the sentence R435 wrote, one commit later.** The fix added
  *"A SINGLE String operand is not ambiguous and IS captured, twelve lines below"*. Capture needs TWO
  conjuncts — one String **and** `PATH_CTOR_OWNERS.contains(owner)` — and the capture had moved ~95
  lines down, not twelve. Falsified on the shipped jar: `new PrintWriter("/tmp/pw.txt")` is one
  determined String, `Fs`-classified, and **not** captured. The comment was corrected, not the code:
  the behaviour is the direction R425 measured, where capturing on position alone published 2,910 fake
  `paths` over 119 jars. **The conjunct was also unpinned** — five arms of
  `StringLocatorTailMaskingTest` covered the one-vs-two-String half and none the owner half; the new
  arm is the only one of six that fails against a mutated engine, which is simultaneously the proof
  the other five never covered it. It points the FLATTERING way (claiming more capture than happens),
  which is why nobody re-read it.
- **R435 — a bolded safety assertion in shipped code was false, and so was a guard it cited.**
  `Candor.java` read *"THIS ADDS NO CAPTURE, ONLY DISCLOSURE"* and *"`pathArgIsSingleString` remains the
  sole authority over what enters `paths`"* twelve lines above a `pathsDirect` write on a descriptor
  `pathArgIsSingleString` rejects. R421's commit message carried the qualifier (*"in the ambiguous
  case"*); the in-code comment dropped it, and the in-code comment is what the next reader believes —
  **R434 is the exact consequence.** The sentence now carries the qualifier and records why. Separately,
  R433's comment cited *"the split-construct/use shape `isEstablishingMember` protects everywhere else
  in this engine"*: there is no `isEstablishingMember` in this engine — `grep` finds the name in that
  sentence and nowhere else. A citation of a guard that does not exist, in the same commit the register
  already records for asserting a property the code did not have.


## [0.38.3] — 2026-09-16

- The `jbang-catalog.json` pin moved to `v0.38.3`, verified by RESOLVING it (HTTP 200).

- No engine change. The `jbang-catalog.json` pin moved to `v0.38.2`, verified by RESOLVING it (HTTP 200)
  rather than by reading the string. Released to keep the family line aligned at 0.38.3.

## [0.38.2] — 2026-09-15

- No engine change. `jbang-catalog.json` pins `v0.38.2`, verified by RESOLVING it (HTTP 200) rather
  than by reading the string — the 0.24 failure was a pin naming a URL that 404'd. Released to keep the
  family line aligned at 0.38.2.

## [0.38.0] — 2026-09-14

- **jbang pin → v0.38.0.** `jbang-catalog.json`'s `script-ref` now names
  `releases/download/v0.38.0/candor-java-0.38.0-all.jar`, moved AFTER the release existed and verified
  by resolving it (HTTP 200, 1,243,992 bytes — byte-identical to the locally built jar) rather than by
  matching the string. At 0.24 this pin named a release that did not exist and `release-preflight [3]`
  passed it green while the URL 404'd for every jbang user.

### ⚠ Fixed

- **R433/R434 — the String-locator tail was closed for `PATH_CTOR_OWNERS` and open for every other `Fs`
  owner.** `new PrintWriter(argv[0])` was charged `Fs` with `incomplete` absent, so `allow Fs <benign>`
  printed *no violations* over a caller-chosen file; `new Formatter(new File(argv[0]))` exited 1 and
  `new Formatter(argv[0])` exited 0 for the same destination. R421's new capture made it newly
  exploitable — a composition that failed closed before now exited 0. The boundary is now DERIVED from
  the classification (`effect == Effect.FS` plus a leading `String`) instead of a second owner list, and
  from the CALL SHAPE instead of a list of handle types: a ctor or static call has no pre-existing
  receiver, so its leading String is its own. **Capture and disclosure are split, and the corpus decided
  that:** capturing across the widened set published 2,910 new "paths" over 119 jars whose seven distinct
  values were `top`, `messages`, two `ResourceBundle` base names, `Operation Cancelled` and `warmup` —
  not one a filesystem path. So the widened set discloses and does not capture; only an owner that names
  a path contributes one. Re-measured: **3,341 rows changed, 0 added, 0 removed, and no path moved at
  all.** Residual: `Class.getResourceAsStream(String)` is an instance call that establishes, so it stays
  uncovered and R433 stays open for it.

- **R421 — the String-locator tail reached no masking guard at all.** Two guards stood either side of it
  and neither covered it: `pathArgIsSingleString` requires the path to be the ONLY String (so a
  two-String ctor's mode or child name is never mistaken for a destination), and `FS_LOCATOR_TYPES`
  excludes `String` (because a String argument to an Fs call is as often DATA as a path). Between them
  sat every path ctor taking the path as a LEADING String with something after it —
  `new FileOutputStream(userPath, true)`, `new RandomAccessFile(userPath, "rw")`,
  `new FileReader(userPath, UTF_8)`. Measured: beside `Files.write(Paths.get("/tmp/benign"), …)`, an
  append to a caller-chosen file reported no incompleteness and `allow Fs /tmp/benign` **exited 0**.
  Identical on the 0.36.1 jar, so pre-existing. The boundary *was* written down — in `FS_LOCATOR_TYPES`'s
  javadoc, as "no worse" — and it was still live; a limitation written as a comment reads as considered,
  which is what stops it being measured.
  The rule splits on how many Strings the ctor takes. **One** is unambiguously arg 0, so it is now
  CAPTURED when determined — which also fixes an over-mask: `new FileOutputStream("/tmp/log", true)` was
  previously uncertifiable, a determined path nobody recorded. **Two or more** cannot be told apart, so
  the surface is disclosed; staying silent because both happen to be literals was the first draft of this
  fix and it left `new RandomAccessFile("/etc/passwd", "rw")` certified by a benign sibling. Visible to a
  reader is not visible to the gate.
  Priced against 119 real jars (515,029 rows): **71 changed, 3 added, 0 removed**, every change in the
  disclosure direction and only ELEVEN a direct call site — each read by name, each a genuine
  runtime-path open (a log file, a metrics writer, `RandomAccessFile(path, mode)`).

## [0.37.0] — 2026-09-13

- **jbang catalog pinned to v0.37.0** — the `script-ref` now names the release this cut publishes.

- **R423 — `java.nio.file.Path.toUri()` is a filesystem STAT that was classified PURE.** Measured on
  JDK 21: `Path.of("/tmp/x").toUri()` is `file:///tmp/x/` when x is an existing DIRECTORY and
  `file:///tmp/x` when it is not, so the value is a filesystem observation. A probe function reading that
  trailing slash was ABSENT from `functions` entirely — a ⟨0.21⟩ purity claim — with `deny Fs` at exit 0.
  **The cause is structural and outlives the verb:** `java.io.File` is a DENYLIST, so auditing it re-reads
  every exemption (which is how `File.toURI` was found); `java.nio.file.Path` is an ALLOWLIST, and nothing
  re-reads what an allowlist omits. Priced at ADDED 11 / REMOVED 0 over 325 jars, ground-truthed in
  `javap`. Fixed with its over-charge control: pure `Path` algebra still certifies.
- **Spec floor 0.36 → 0.37** (the STAT-LOCATOR rung), and `assert-audit` + `workflow-check` now run in CI.

- **⚠ `File.toURI()` STATS, and it was carved out as PURE — a silent under-report over a real syscall.**
  `isPureHandleAccessor`'s `java.io.File` case listed `toURI` among the pathname accessors that "touch NO
  filesystem". It appends a trailing slash when the pathname is a directory, so it calls `isDirectory()`.
  MEASURED on JDK 21, not read off the name: `new File("/tmp/d").toURI()` is `file:/tmp/d/` when the
  directory exists and `file:/tmp/d` when it does not. A verb whose OUTPUT depends on the filesystem has
  read the filesystem.

  The tell had been in the same list all along: `toURL` is ABSENT from it (so it correctly returned Fs
  whole-owner) and `toURL` is implemented as `toURI().toURL()`. One list gave two answers for one syscall,
  decided by which spelling the caller used. A smoke assertion — `absent "File.toURI is pure"` — was
  standing guard over the wrong answer, which is why it survived; it is now a `want … 'Fs'`.

  MEASURED, `bin/corpus-ab.py` over the same 122 jars, PRE = the R409 commit: **ADDED 14, REMOVED 0,
  CHANGED 110** (`inferred` +14 / ~45). The 14 ADDED are the sin's signature — functions candor OMITTED
  entirely, which under ⟨0.21⟩ is a positive purity claim: `org.apache.commons.io.FileUtils.toURLs`
  (`files[i].toURI().toURL()` in a loop, ground-truthed in `javap`), ant's `Locator.fileToURL` and
  `Launcher.getJarArray`, woodstox's `URLUtil.toURL`, jdom's `SAXBuilderEngine.fileToURL`, junit's
  `FileSource.getUri`/`DirectorySource.getUri`, logback's `FileUtil.fileToURL`, plexus's `FileUtils.toURLs`.
  Every `calls` movement in the 110 is an ADDED edge to one of those newly-reported nodes; none was removed.

- **⚠ An Fs call NAMES ITS OWN FILE, and a file nobody captured leaves the `paths` surface incomplete —
  SOUNDNESS R409 (and the java half of R414).** The only Fs masking guard fired at the path-ESTABLISHING
  call (`Path.of`/`Paths.get`/a path ctor with a single String literal), so a locator that arrived ALREADY
  BUILT was never examined. Both spellings certified under `allow Fs /tmp/benign` beside one benign sibling
  literal, exit 0, nothing disclosed:

      void f(java.nio.file.Path p) { Files.write(Paths.get("/tmp/benign"), b); Files.exists(p); }
      void f(java.io.File h)       { Files.write(Paths.get("/tmp/benign"), b); h.exists(); }

  This is the AS-EFF-008 gate evasion `Literals#literalArgsInWindow` was written to kill for Net and Db and
  was never migrated to Fs — the Net GENERAL RULE ("a Net call that contributes no visible host leaves the
  surface incomplete") now stated for Fs. The locator is read from the DESCRIPTOR: a `Ljava/nio/file/Path;`
  or `Ljava/io/File;` operand, at the receiver or at any argument, IS the file; a handle receiver
  (`FileOutputStream`, `FileChannel`, `InputStream`) is not, so `out.write(b)` names nothing and makes no
  claim in either direction.

  **A DETERMINED path is still credited, and that control is half the change.** `Path p = Paths.get("/lit");
  Files.write(p, b)` has no literal in `Files.write`'s own argument window, so a naive port of the per-call
  window would have marked a fully visible path incomplete (the live behaviour of two other engines, R416).
  Determination is answered by the value's own provenance — a new `pathLit` on the analyzer's `ProvValue`,
  carried through locals, inline construction, `new File("…")` and `toPath()`/`toFile()`, and collapsing to
  indeterminate at a disagreeing join.

  MEASURED, `bin/corpus-ab.py`, PRE = a worktree at 67fd1b1: **122 third-party jars, 221,864 rows —
  ADDED 0, REMOVED 0, CHANGED 8,174, every one of them `incomplete` GAINING `Fs` and none losing it;
  `inferred` unchanged (0).** Of those 8,174, only **36** were certifiable before (a visible `paths`
  surface and no incompleteness) and are not now — all 36 audited, all genuine masking: `kotlin.io.path
  .copyToRecursively(source, target, …)` was certified by the `""`/`".."` literals beside it while
  stat-ing and `toRealPath()`-ing both caller-supplied trees; `org.xnio.Xnio.openFile(File, FileAccess)` by
  `/dev/null` and `NUL` while opening the caller's file; 21 rows of junit-platform-launcher by `"."`. A
  second corpus (candor-java's own classes + the 5 standard jars, 6,956 rows) moved 44 rows the same way,
  including `org.sqlite.util.OSInfo.isMusl`, whose `/proc/self/map_files` and `/etc/os-release` literals
  were certifying a `Path.toRealPath()` on every symlink under them. Reach on the changed branch: 174
  marked call sites, 2 credited-determined, 32 no-locator.

## [0.36.2] — 2026-09-12

- **jbang catalog points at the 0.36.2 jar.** Moved after the release existed, not before: 0.24 shipped a
  jbang pin to a tag that was never cut, so `release-verify.sh` RESOLVES the `script-ref` URL rather than
  string-matching it.

- **`ci/self-gate.sh` is now its own one-line CI step — SOUNDNESS R406.** As part of a `run: |` block it
  was invisible to `bin/gates.sh`, which builds the per-repo gate list from `run:` steps: the block was
  named as an un-run `~` line and `bash ci/self-gate.sh` appeared **zero** times among the runnable
  gates, so the local gate list could not run it and the 0.36.1 cut did not. That is the exact gate the
  family's own cautionary tale is about — candor-swift's `main` sat red for four commits because
  `self-gate` was the one gate never run locally. CI executes the same two commands in the same order;
  only the step boundary moved. Run for the first time from the gate list on 2026-09-12: **OK.**


## [0.36.1] — 2026-09-11

- **No engine change in this cut.** This release is a family build bump: the analysis changes are in candor-rust and candor-swift (see their changelogs), and the spec did not move. This engine's classifier, gate and report behaviour are unchanged from 0.36.0.

- **jbang catalog points at the 0.36.1 jar.** Moved after the release existed, not before: 0.24 shipped a
  jbang pin to a tag that was never cut, so the `script-ref` URL is resolved by `release-verify.sh` rather
  than string-matched.

## [0.36.0] — 2026-09-09

- **jbang catalog points at the 0.36.0 jar.** The pin moves only after the release exists — verified
  resolvable rather than assumed: the `script-ref` URL returns HTTP 200.

- **⟨0.36⟩ floor declared.** No engine change in this release — the `SPEC_VERSION` constant is the
  change. A release review established that leaving this repo out of the cut would fail
  `release-preflight` check [1] (which reads all seven declarations unconditionally), `spec-bump.sh
  --check`, and `candor doctor` for every user running this engine alongside another; SPEC §1 also
  requires the reference engine to declare a new rung first.

- **jbang catalog points at the 0.35.1 jar.** The pin moves only after the release exists, because it
  names a release-download URL — resolved, not assumed: the script-ref returns 200.

## [0.35.1] — 2026-09-07

- ⚠ **SOUNDNESS R274 / R248 / R258 — the SLOT-vs-VALUE operand-stack index. Three cardinal sins from one
  arithmetic error, all three PUBLISHED in 0.34.0 and 0.35.0, plus a fabrication in the other direction.**

  ASM's `Frame` stack holds **one entry per VALUE**; `Type.getSize()` counts a `long`/`double` as two.
  Nine helpers across `Candor.java`, `Interp.java` and `Cha.java` summed sizes to index the stack, so any
  category-2 operand made each of them read *below* the value it wanted. The predictive rule: **argument
  *k* is misread iff a `long`/`double` sits at descriptor position ≥ *k*, and the RECEIVER is misread iff
  the descriptor holds one anywhere.** All nine now share one authority — `Candor.argValueIndex` /
  `Candor.receiverValueIndex` — and the size-summing copies are deleted.

  **What was silent, measured on a jar built from the `v0.35.0` tag and executed (70 generated cells, every
  one compiled, run, and its effect observed):**

  - `Interp.monomorphicReceiver` — **the widest, and on an UNBOUNDED surface.** A non-null result switches
    OFF the CHA over-approximation. `new StringBuilder().append(h.work(1L))` read the StringBuilder as
    `h`'s receiver: the interface call resolved to nothing, edged to nothing, disclosed nothing —
    `inferred: []`, `calls: []`, over a callback that really wrote a file. Drop the `long`, or drop the
    `new`, and the same call is `['Fs']` with its edge. Any virtual/interface call whose descriptor
    carries a `long`/`double` was a candidate; no table bounded it.
  - `Candor.handoffTaskArg` (R248) — **every periodic scheduling hand-off in the JVM.** One category-2
    argument after the task returned the RECEIVER; two drove the index negative and returned `null`.
    12 of 22 measured hand-off cells were silent, and over a tree holding only the silent method all
    policy forms — `pure`, `deny Fs`, `deny Unknown`, `deny Fs`+`deny Unknown`, and both caller-scoped
    forms — exited 0.
  - `Candor.receiverProv` (R258 + R17) — `InputStream.skip(long)`, `InputStream.skipNBytes(long)` and
    `Reader.skip(long)` are the only three verbs of `isAbstractStreamIo`'s own list the JDK spells with a
    `long`, and they were exactly the three the stored-stream charge and the entry-point stream
    disclosure could not locate.

  **The same arithmetic FABRICATED.** Four measured cells charged a `task-handoff` Unknown against a
  provably-pure program — `timerField.schedule(new EmptyTask(), 1L)` read the opaque *receiver* as the
  task. `Interp.argsTainted` likewise walked past the argument block into the receiver and raised an
  AS-EFF-007 injection-surface advisory for `in.skip(2L)`, whose only argument is a constant.

  **AFFECTED SURFACE** (the rule applied by descriptor to every method in the affected tables — 16 of 199):
  `Timer.schedule(TimerTask,long)`, `(TimerTask,Date,long)`, `(TimerTask,long,long)`,
  `Timer.scheduleAtFixedRate(TimerTask,Date,long)`, `(TimerTask,long,long)`; `schedule(Runnable,long,
  TimeUnit)`, `schedule(Callable,long,TimeUnit)`, `scheduleAtFixedRate(Runnable,long,long,TimeUnit)` and
  `scheduleWithFixedDelay(Runnable,long,long,TimeUnit)` on both `ScheduledExecutorService` and
  `ScheduledThreadPoolExecutor`; `InputStream.skip(long)`, `InputStream.skipNBytes(long)`,
  `Reader.skip(long)`. **Unaffected and verified so:** `submit`/`execute`, every `CompletableFuture`
  verb, `new Thread(r)`, all eight sync-callback-invoker owners, `Timer.schedule(TimerTask,Date)` and
  every `isEqualsHashSink` overload — their descriptors carry no category-2 argument.

  **Two sites keep `Type.getSize()` and must not be "fixed":** `Candor.paramLocalSlot` and
  `Interp.paramSlots` address LOCAL-VARIABLE slots, where a `long` genuinely does occupy two. The
  discriminator — frame-STACK index (values) vs frame-LOCAL index (slots) — is now written at
  `argValueIndex`, because a text grep for `getSize()` cannot tell them apart and that is how the
  boundary was first drawn wrong.

  **`Cha.fieldBoundImplementors` was MEASURED NON-SILENT** before the fix: a SAM carrying a `long` lost
  the field's lambda binding and fell back to the pre-existing CHA/Unknown path, disclosing
  `['Unknown'] dispatch:…`. It is folded into the one authority as a precision win, not as a sin fix.

- **R275 — `StructuralDispatchTest`'s one long-bearing hand-off assertion was green on a fabricated
  reason.** `timer.schedule(tt, 0L)` passed on the broken engine because the misread returned the opaque
  PARAM receiver, which is itself Unknown-worthy. Two spellings that cannot go green that way — a
  provable `new` receiver, and two category-2 arguments — are added beside it; both were absent from
  `functions[]` on the published 0.35.0 jar.

- **SOUNDNESS R249 (gate half) — the native/jar parity gate could not see any of the three bundled
  classifier indexes go missing.** No engine behaviour changes; this is entirely about the instrument.

  **What was measured.** candor ships `candor/jdk-supertypes.idx.gz`, `candor/jdk-sams.idx.gz` and
  `candor/jdk-hof-invokes.idx.gz` as jar resources, each reaching the native image through one
  `-H:IncludeResources` line in `build.gradle.kts`. Strip any one from the shipped fat jar and rescan:
  exit **0**, **zero stderr lines**, and rows simply leave `functions[]` — the cardinal-sin shape.
  `native.yml`'s parity check is the only thing in the project that compares the native binary against
  the jar, and over its target (`build/classes/java/main`) stripping any of the three left **610
  functions / 1,397 analyzed and a byte-identical envelope**. Its non-vacuousness control (jar leg must
  find ≥100 functions / ≥500 analyzed) passed throughout, because that control proves the SCAN found
  something, not that a RESOURCE was consulted.

  **The supertype index's blindness needed a different experiment, and that is a correction to how this
  was first measured.** `Cha.JdkSupers` is read ONLY when `ClassReader` throws, which on the JVM never
  happens — the class is gated behind `IN_NATIVE_IMAGE` and is not even loaded from the jar. So
  stripping it from a jar is a *guaranteed* no-op and says nothing about the native leg. Re-measured
  properly, in a throwaway worktree whose `Cha.externalSupersSplit` was patched to force the
  `ClassReader` read to fail for every external name (the native image's real condition): the existing
  parity target is byte-identical **with and without** the index, so the gate was blind to it too — the
  same conclusion, on evidence that can actually support it.

  **Two halves, and the local one is deliberately the load-bearing one.**
  `./gradlew verifyNativeImageResources` compares the resources `processResources` really produced
  against the `-H:IncludeResources` patterns the build really declares, **in both directions** (an
  unbundled resource AND a pattern that matches nothing), reading the patterns off the `graalvmNative`
  extension rather than repeating them. It needs no GraalVM, runs as a `processResources` finalizer and
  as an explicit step in `ci.yml` and `native.yml`. Falsified: deleting each of the four
  `-H:IncludeResources` lines in turn fails the build naming that resource, and adding a pattern that
  matches nothing fails it the other way; restored, green.

  The behavioural half is `src/nativeParity` — a fixture built so each index changes a NAMED ROW —
  scanned as a second parity target, with the verdict moved out of the workflow heredoc into
  `ci/native-parity.py` so it can be attacked without a native-image toolchain (corpus brief §M: the
  ~4-minute build is upstream of the comparison, so its cost is not the comparison's cost). The marker
  rows are checked on BOTH legs, so a failure names the missing resource instead of leaving a reader to
  infer it from a diff of absent rows. `ci/native-parity-selftest.sh` runs the fixture first (five arms,
  five witness appends — §E3, because every marker is an absence claim in disguise), then hands the
  checker a whole jar's report against a stripped jar's report and requires RED **naming the resource**,
  for each index a jar-side experiment can move.

  **Which interface the SAM arm had to use is a measurement, not a preference.** The obvious R191
  spelling, `IntSupplier::getAsInt`, is NOT sensitive to `jdk-sams.idx.gz` — `isJdkFunctionalSam`
  short-circuits every `java/util/function/` owner through the hand-written `FUNCTION_PKG_SAM` set — and
  `Comparator` is one of the eighteen entries in `SAM_OF`, which `samNameOf` consults first.
  `java.lang.Iterable` is in neither, so the index is its only answer.

  **What only CI can verify, stated rather than implied.** The supertype arm's teeth exist only on the
  native leg, for the reason above; the selftest asserts that jar-side no-op explicitly so a future
  reader cannot mistake its silence for coverage, and fails loudly if the native-only invariant ever
  stops holding. A dropped `-H:IncludeResources=candor/jdk-supertypes\.idx\.gz` line is caught locally
  by `verifyNativeImageResources`.

  Still open (queued separately, deliberately not done here): **a missing index is silent.** Loading one
  must fail loud or hedge the envelope — the report currently makes a full-confidence purity claim over
  a classifier that was never loaded.

- **⚠ SOUNDNESS R237 — an invoking higher-order function `isInvokingHof` did not name was SILENT, even
  for an interface the set DOES cover.** Ground truth EXECUTED against a jar built at `61fb0b4` (R236's
  commit, so the interface set is already the wide one and cannot be the cause):
  `Optional.orElseGet(supParam)` and `Objects.requireNonNullElseGet(x, supParam)` ABSENT from
  `functions[]` while `List.removeIf(pParam)` in the same class discloses
  `callback:java.util.function.Predicate.test`. `Supplier` is inside the interface set; the HOF was the
  problem. `isInvokingHof` is a hand-written allowlist of 27 simple names and an allowlist fails toward
  SILENCE.

  **The enumeration is the work, and it is not a list a person can write.** `List.sort` does not invoke
  the comparator — it forwards it to `Arrays.sort`, which forwards to `TimSort.sort`, which forwards to
  `binarySort`, which invokes it. So `generateJdkHofInvokes` asks the JDK (§G): ASM's own
  `SourceInterpreter` over every JDK method taking a functional-interface parameter, plus a fixpoint
  through the forwarding edges, plus two shapes it must see through — a CHECKCAST (erasure) and an
  IDENTITY WRAPPER, both DERIVED rather than listed, because `Objects.requireNonNullElseGet`'s
  `supplier.get()` receiver is `(Supplier) requireNonNull(supplier, "supplier")`. **1,623 (name,
  descriptor) entries, 412 simple names the hand list never had** — `orElseGet`, `orElseThrow`,
  `thenApply*`/`whenComplete*`/`handle*`/`exceptionally*`, `setAll`, `getAndUpdate`/`updateAndGet`,
  `forEachRemaining`, `binarySearch`, `Subject.doAs`, `System.Logger.log`, …

  **Unioned with the name list, never substituted for it** — an abstract interface method whose
  implementation wraps the callback in a lazy pipeline (`Stream.map`) has no body to read, so dropping
  the hand list would be the silent direction. **Keyed by (name, descriptor), not by owner**, because the
  bytecode owner is often an implementation class that inherits the method (`ArrayList.removeIf`) and an
  owner-keyed index would need a resolution walk that fails silent. The collision that key allows is an
  OVER-report, bounded by the interface gate — measured, not asserted: over 395 jars the index admitted
  `String.join(CharSequence, Iterable)` 65 times, `CollectionsKt.toSet(Iterable)` 39 and
  `IOUtils.close(Closeable)` 7, and every one charged NOTHING.

  **A/B over 395 gradle-cache jars, keyed on EVERY field, 580,538 common rows: ADDED 290 · REMOVED 0 ·
  CHANGED(every field) 481 · CHANGED(inferred) 195.** Instrumented at 1,669 events over 1,361 distinct
  sites. No channel lost an entry except `overdeclared` (96 rows, every lost entry `Unknown` on a method
  that now really performs it). The largest cluster is commons-lang3 (122 + 99 rows across two versions)
  and it is ONE shape: `Validate.notNull(obj, msg, values)` compiles to
  `Objects.requireNonNull(obj, toSupplier(msg, values))`, so the supplier is a CALL RETURN — R217's
  residual (3), disclosed rather than resolved, propagating through a library everything uses. **The
  recall, ground-truthed from `javap`:** undertow's `GSSAPIAuthenticationMechanism.runGSSAPI` does
  `new AcceptSecurityContext(...)` then `Subject.doAs(subject, action)` and gained **Clock and Rand**
  from the action's own body — a concrete effect the engine had been dropping entirely, and the only row
  in the whole A/B that gained one.

  **A bug the sweep really had, kept as a regression guard.** ASM's operand stack is VALUE-indexed, not
  slot-indexed: summing `Type.getSize()` to locate the receiver puts it one entry too low for every call
  with a `long` or `double` argument. `OptionalDouble.ifPresentOrElse(DoubleConsumer, Runnable)` came
  back naming only the `Runnable`; counted rather than sized it names both, and **155 further entries
  appeared**. `theIndexIsBundledAndAnswersTheHofsThisRowIsAbout` asserts all four primitive overloads.

  **Residual:** an invoking HOF whose implementation defers the callback into another object still needs
  the hand list (`Stream.collect(Supplier, BiConsumer, BiConsumer)` is silent), and `ThreadLocal.withInitial`
  is correctly NOT charged — it stores the supplier, which is the engine's settled stance on deferred
  containers.

- **⚠ SOUNDNESS R236 — `Comparator` and its family were outside EVERY arm that charges a callback, so
  `xs.sort(cmpField)` AND a direct `cmp.compare(a, b)` were both silent.** Ground truth EXECUTED
  against a jar built at `9dfd5d2`: eighteen probe methods whose callback really writes a file are
  ABSENT from `functions[]`, and `deny Unknown <method>` exits **0** on every one of them against exit
  1 on `removeIf(pParam)` in the same class. `Comparator`, `FileFilter`, `FilenameFilter` and the two
  `PrivilegedAction`s lived only in the WIDER interface set, which gates the two arms that resolve a
  NAMED impl — so a comparator got an edge when it arrived as `new MyCmp()` and nothing at all in every
  other spelling, including the LAMBDA one (`xs.sort((a,b) -> c.compare(a,b))`, whose body is judged by
  the same branch one frame in).

  **The direct-invoke cell is why this was its own row.** R217's mechanism is "an argument handed to an
  invoking higher-order function"; `cmpParam.compare("a","b")` fires with no higher-order function
  anywhere. R217 BUILT and MEASURED the wider set in its opaque arm alone — +1,697 rows over 395 jars,
  596 in assertj-core and 560 in jandex — and it still left the direct invoke silent, so it was
  rejected. The set was never the problem; asking it in one arm out of four was.

  **What changed: one set, asked by every arm.** `isHofFunctionalIface` is gone; `isFunctionalIface` is
  the single membership authority, consulted by the direct-invoke branch (through `isJdkFunctionalSam`),
  by R183's creation-site arm, by R217's opaque arm, by `namedFunctionalToHof` and by
  `functionalSamSurface`. The SAM NAME comes from `samNameOf` — R191's JDK-derived index — rather than
  a second hand-written list (§G), which is what keeps `Comparator`'s eleven `default`/`static` members
  (`reversed`, `thenComparing`, `comparing`, …) out of it.

  **A provable `null` is not a callback, and this is where that guard became testable.** `xs.sort(null)`
  is natural ordering; charging `Unknown` there claims candor cannot rule out an effect that provably
  cannot occur. R217 wrote the guard as `declType == null`, measured 0 rows, found no runnable fixture
  could discriminate it inside `java/util/function/` (every invoking HOF there throws on null) and
  DELETED it rather than ship an untestable narrowing. Widening to `Comparator` gives it a fixture. It
  is `ProvValue.nullConst` — a dataflow fact that collapses at a join — and NOT `declType == null`,
  which is also null for a merge and for an array read. Still 0 rows over the same 395 jars; kept
  because it can now be made to fail.

  **A/B over 395 gradle-cache jars, keyed on EVERY field, 578,461 common rows** (347 jars have rows; 48
  are annotation-only and scan to zero rows in BOTH engines): **ADDED 2,077 · REMOVED 0 ·
  CHANGED(every field) 2,814 · CHANGED(inferred) 534.** Pre-image built from a jar at `9dfd5d2`.
  INSTRUMENTED, because an unchanged row is not evidence the new code ran: 1,368 events at 734 distinct
  sites — opaque arm 628 sites, private-forwarding param count 83, direct invoke 23, **method-reference
  creation site 0**. That last zero is stated rather than buried: the reference arm's evidence is the
  executed probe and `theFourSpellingsAgreeOnTheComparator`, not the corpus. No channel lost an entry
  anywhere except `overdeclared` (130 rows), which is `declared - performed` shrinking because
  `performed` grew. All 534 `inferred` moves are a strict addition of exactly `Unknown`; no added row
  claims a concrete effect, and 908 of the added rows claim no effect at all (they surface only through
  `ReportWriter`'s existing "the class declares a capability" rule). Bucketed from `javap`, never from
  candor's own report: pcollections' `KVTree` really does `invokeinterface Comparator.compare` on a
  caller-supplied comparator at seven sites (its 358 rows are that closure); commons-io's
  `FileUtils.listFiles(File, FileFilter)` really hands the caller's filter to `File.listFiles`; jandex's
  `Type.<init>` really sorts with one.

  **Residual, stated not implied.** An opaque callback whose `declType` names a class that is IN THE
  SCAN is hedged rather than resolved — junit's `Sorter.orderItems` passes `this` to `Collections.sort`
  and gets `Unknown` although `Sorter.compare` is right there. That is R217's residual (3) one interface
  over, and it stays: `declType`'s own contract forbids using it to NARROW. The other residual is the
  OWNER LIST itself — `ThreadFactory.newThread` is still silent — pinned by
  `theRemainingBoundaryIsTheOwnerListNotTheInterfaceKind`, which REPLACES
  `theRemainingBoundaryIsTheInterfaceSetNotTheOpaqueness`.

- **⚠ SOUNDNESS R217 — an OPAQUE callback (one arriving as a field or a parameter) handed to a
  higher-order function read SILENT-PURE, while its lambda and method-reference twins disclosed.**
  `xs.removeIf(pParam)` and `m.computeIfAbsent(k, fnField)` were ABSENT from `functions[]`, ground
  truth EXECUTED — the run really performs the effect, five writes, one per driven arm. `deny Unknown`
  over those methods goes **exit 0 → 1**. The one-variable twins `xs.removeIf(x -> p.test(x))` and
  `xs.removeIf(p::test)` were already `['Unknown']` on the same engine.

  **The row's premise was half wrong, and that decided what gets fixed.** R217 says the site is "silent
  in EVERY spelling". Measured on the shipped engine that is TRUE for `xs.sort(cmpField)` and FALSE for
  `removeIf`/`computeIfAbsent`: the discriminator is not the higher-order function, it is the
  INTERFACE. `Predicate` and `Function` are in `java/util/function/`, which `isJdkFunctionalSam`
  covers, so the lambda body's own `p.test(x)` read and R183's creation-site arm both fire;
  `Comparator` is outside it, so nothing charges it anywhere — `cmpParam.compare(a, b)`, invoked
  DIRECTLY one frame shallower with no higher-order function involved at all, is silent too. Two
  mechanisms in one row. This closes the first. The second is R183's stated residual (2), still OPEN,
  and now pinned by `theRemainingBoundaryIsTheInterfaceSetNotTheOpaqueness`, which REPLACES
  `theRemainingBoundaryIsTheOPAQUECallbackNotTheSpelling`: the boundary moved from OPAQUENESS to the
  INTERFACE SET.

  **No table is widened (§G).** R217 was filed as needing `Rules.SYNC_CALLBACK_INVOKERS` /
  `FOR_EACH_FAMILY` widened by hand — the fabrication direction. It does not: `isInvokingHof` is
  already the engine's authority for "does this library higher-order function invoke the functional
  argument it is handed", answering exactly that question at exactly this call site for the
  `new EffImpl()` arm one branch up, and it names `sort`, `computeIfAbsent` and `removeIf`. Three arms
  reach one HOF argument and only two were answered: a `new EffImpl()` resolves to its SAM surface, a
  lambda or method reference is edged at its creation site (`fromIndy`), and an OPAQUE value — which
  has no creation site in this method at all — got nothing. Both invoker tables are untouched and keep
  answering the arg0 hand-off question they were built for.

  **Which interfaces, measured rather than reasoned.** The claim is parity with the arms that already
  charge, so the gate is `isFunctionalIface` — `java/util/function/` + `Runnable` + `Callable`, the set
  `isJdkFunctionalSam` uses. The wider `isHofFunctionalIface` (adding `Comparator`, `FileFilter`,
  `FilenameFilter`, `PrivilegedAction`) was BUILT and RUN over the same corpus: ADDED 2,155 rather than
  458 and CHANGED(inferred) 865 rather than 338, 596 of the extra rows in assertj-core and 560 in
  jandex, over `Comparator.comparing(…)`-shaped plumbing — and it charges where the direct
  `cmp.compare(a, b)` invoke stays silent. Not taken.

  **Which direction this fails in.** `isInvokingHof` is an ALLOWLIST: an invoking HOF it does not name
  leaves the site SILENT (an under-report), and a sink that merely stores the callback is never
  charged. The denylist form was tried at this exact site before and MEASURED wrong —
  `!isStoringContainerCall` fired for ANY external non-store and fabricated on
  `Objects.requireNonNull(c)` / `Optional.ofNullable(c)` / `map.getOrDefault(k, c)` /
  `new TreeMap<>(cmp)`.

  **A/B over 395 gradle-cache jars, keyed on EVERY field, 578,003 common rows: ADDED 458, REMOVED 0,
  CHANGED(every field) 963, CHANGED(inferred) 338.** Pre-image built from a stashed tree, not from a
  flag. Instrumented, because an unchanged row is not evidence the new code ran: 351 events at 298
  distinct sites in 60 jars. Bucketed by MECHANISM from `javap`, never from candor's own report — 187
  `aload` of a parameter or local, 25 field reads, 128 the return of another call, 11 mixed. The first
  two are RECALL: commons-lang3 `Memoizer.compute` reads its user-supplied `mappingFunction` field
  straight into `ConcurrentMap.computeIfAbsent`; guava `Synchronized$SynchronizedMap.computeIfAbsent`
  and hibernate `LongStreamDecorator.filter` forward a caller-supplied `Function`/`LongPredicate`;
  jackson `ObjectNode.removeIf` forwards its `Predicate` into `Collection.removeIf`. The third is an
  honest disclosure that is also an IMPRECISION where the returned lambda was itself in scope
  (`DaggerStreams.instancesOf(Class)` feeding `Stream.flatMap` is the largest cluster) — stated here
  rather than implied.

  **All 796 touched rows accounted for, not sampled (§E1).** REMOVED is 0, no row lost an effect in
  `inferred`, and no row lost an entry in `declared`, `unresolved`, `direct`, `calls` or `unknownWhy`;
  the only shrinking channel is `overdeclared` (72 rows), which is `declared − performed` with
  `performed` growing. 213 rows are themselves instrumented sites, 396 reach one along the report's own
  call edges, and the remaining 187 claim NO effect at all (`inferred: []`, nothing in any channel):
  every one has a non-empty class-declared set, so they surface only through `ReportWriter`'s existing
  "the class declares a capability" rule once a sibling discloses. No added row claims a concrete
  effect; every gain is exactly `Unknown`.

  **Teeth, revert-tested by reverting.** Stashing only the source change turns FOUR rows red. Each
  design choice has its OWN discriminating row, verified by degrading it: forcing `isInvokingHof` true
  reddens `aNonInvokingSinkGainsNothing`; dropping the `fromIndy` gate reddens
  `aLambdaOrMethodReferenceAtTheSameHofIsUnchanged`; widening the interface set reddens
  `theRemainingBoundaryIsTheInterfaceSetNotTheOpaqueness`; dropping the arg0 hand-off guard, or
  widening it from `i == 0` to any argument, reddens
  `theForEachHandoffKeepsItsSingleReasonAndThePrimitiveOneIsNotLost`; forcing the project-owner gate
  true reddens `aProjectOwnedHofIsAnalysedNotDisclosed`. A first draft of the over-charge control used
  `Objects.requireNonNull(f)` / `Optional.ofNullable(f)` / `Stream.of(f)` and SURVIVED its own
  degradation — every one of those parameters erases to `Object`, so the interface gate excluded them
  and the allowlist was never consulted. It read as coverage of the allowlist and was coverage of
  erasure; it is replaced by sinks with genuinely `java.util.function`-typed parameters
  (`Comparator.comparing`, `Collectors.groupingBy`/`toMap`, `Function.andThen`, `Predicate.and`).

  **A null-constant guard was written, measured and deleted.** Skipping on a null `declType` looked
  obviously right, but inside this interface set every invoking HOF NPEs on a null argument, so no
  runnable fixture could discriminate it, and over the 395 jars it moved ADDED/REMOVED/CHANGED by 0 on
  every field. An untestable narrowing of a sound over-approximation is the shape that becomes a silent
  under-report later.

  **Residuals, stated.** (1) `Comparator`/`FileFilter`/`FilenameFilter`/`PrivilegedAction` are outside
  every arm that charges a callback, so `xs.sort(cmpField)` AND `cmpParam.compare(a, b)` are both still
  silent; closing that means widening `isJdkFunctionalSam` for every arm together. (2) An invoking
  higher-order function `isInvokingHof` does not name is still silent — `Optional.orElseGet(supParam)`
  is one. (3) Jar/native parity unverified on this box (GraalVM absent).

- **⚠ SOUNDNESS R183 — a method reference handed to a higher-order function the invoker allowlist does
  not name read SILENT-PURE, while the lambda spelling of the same expression disclosed.**
  `Optional.ofNullable(sup).map(Supplier::get)` was ABSENT from `functions[]`; `map(s -> s.get())` is
  `['Unknown']`. One variable: the spelling. `deny Unknown app.R183.viaMethodRef` goes **exit 0 → 1**
  (the lambda twin was 1 on both arms), ground truth EXECUTED — both spellings really write the probe
  file. Scoped `deny Fs` and `pure` are 0 on every arm including the twin, so neither discriminates
  anything here; scoped `deny Unknown` is the one that does. R179 closed the same false premise at the
  HAND-OFF site, so it reached only the higher-order functions `Rules.SYNC_CALLBACK_INVOKERS` /
  `FOR_EACH_FAMILY` name — which is almost none of them.

  **No table is widened, and the question the row was filed as does not have to be answered.** R183
  was filed as "now widen the invoker allowlist", the FABRICATION direction, resting on a distinction —
  does this HOF invoke its callback synchronously, in the caller's frame — that no JDK signature,
  `@FunctionalInterface` marker or `default`-with-a-body carries. Nothing at a CREATION site needs it,
  because **the lambda arm has never known what the sink does either**: `handleInvokeDynamic` edges a
  lambda at its creation site unless it ESCAPES UNINVOKED (`lambdaEscapesUninvoked`) or feeds a curated
  deferred container (`feedsDeferredFactory`), and that one flag is the engine's settled stance on lazy
  and stored sinks. Measured on the pre-fix jar, which is why `Stream.map` is not the hazard it looks
  like: `list.stream().map(s -> s.get())` with NO terminal operation is ALREADY `Unknown` there, and so
  are `Optional.map`, `collect` and `submit`, while `this.f = () -> …`, `return () -> …` and
  `queue.add(() -> …)` are ALREADY silent. The method-reference spelling was simply never asking.
  `SYNC_CALLBACK_INVOKERS` and `FOR_EACH_FAMILY` are untouched and stay the authority for the different
  question they answer — an OPAQUE callback (a field, a param) at a site with no indy to attribute to.
  That silence is still OPEN and is now pinned by
  `theRemainingBoundaryIsTheOPAQUECallbackNotTheSpelling`, which replaces the boundary row this fix
  made obsolete.

  **The predicate is borrowed, not invented (§G).** The gate is `isJdkFunctionalSam` — the predicate
  that already decides the lambda arm at `handleMethodInsn`'s unpinned-SAM branch — and the CHA fan-out
  is consulted FIRST, exactly as it is there and in the project-owner branch of `handleInvokeDynamic`,
  so a scanned project that implements `Function` resolves to the real body instead of degrading to a
  disclosure. Keying on `samNameOf` (R191's 732-interface JDK index) was tried and MEASURED first, and
  REJECTED: it charges `Unknown` over `stream().map(Iterable::iterator)`, `map(Principal::getName)`,
  `sorted(c::compare)` and `map(m::matches)` where `x -> x.iterator()` and `p -> p.getName()` stay
  pure, because those SAMs are ordinary κ-covered JDK calls — a NEW fabrication on the front door of
  `Stream`, which is the outcome this row must not have. (It follows that R179/R191's "the lambda twin
  discloses" holds only inside `java/util/function/` + `Runnable` + `Callable`; for `Iterable::iterator`
  at an ALLOWLISTED invoker they already charge where the lambda does not. Left alone — narrowing that
  is the under-report direction and a separate row.)

  **A/B OVER 395 GRADLE-CACHE JARS, KEYED ON EVERY FIELD, 577,836 common rows:**

      ADDED 167   REMOVED 0   CHANGED(every field) 415   CHANGED(inferred only) 73

  **And it is RECALL evidence, not only an over-charge control** — said here rather than implied.
  Instrumented, because an unchanged row is not evidence the new code ran: a counter in the changed
  branch records **72 events at 70 distinct call sites in 30 jars** — 36 disclosures and 36 CHA
  resolutions. 21 of those 70 sites were read from the BYTECODE (`javap -v`, never from candor's own
  report), covering every distinct mechanism, and every one is a caller-supplied callback that really
  runs: `sdk-core` `ClientOverrideConfiguration.defaultProfileFile` is literally
  `Optional.map(Supplier::get)` over a user-settable `Supplier<ProfileFile>`; `spring-web`
  `AbstractClientHttpRequest.doCommit` / `AbstractServerHttpResponse.doCommit` are
  `commitActions.stream().map(Supplier::get).collect(…)` over callbacks registered by
  `beforeCommit(…)`; `commons-lang3` `ObjectUtils.getFirstNonNull` and `EnumUtils.getEnumMap`;
  `spring-hateoas` `Links.andIf(boolean, Supplier<Link>…)`; `assertj` `NioFilesWrapper.newDirectoryStream`
  (a caller `Predicate` invoked per directory entry); `javac`'s own `Operators.initOperators`. Zero
  fabrications found.

  **The 167 ADDED rows audited in FULL, not sampled (§E1).** 129 claim NO effect at all
  (`inferred: []`): they become visible only through `ReportWriter`'s existing "the class declares a
  capability" rule once a sibling method discloses, and every one was checked to assert nothing in any
  channel. The other 38, and all 73 `inferred` changes, were traced by call path to one of the
  instrumented origins — 110 of 111 automatically, and the one exception (`xnio-api`
  `ByteBufferPool.runWithCache`, `dispatch:` from a `Runnable::run` fan-out of 17) read from bytecode
  by hand. REMOVED is 0, so no row moved toward silence.

  **A key two paths spell differently, caught in the same file (§F1 q7).** Eight of the nine `DISPATCH`
  reason producers render the owner DOTTED (`min.owner.replace('/', '.')`); the project-owner branch of
  `handleInvokeDynamic` renders it with SLASHES, and `xnio-api` 3.8.16 carries both `dispatch:java.lang.Runnable.run` and
  `dispatch:java/lang/Runnable.run` in ONE report. This line emits the dotted form. The neighbour's
  slash spelling is pre-existing, is NOT fixed here, and is reported as its own finding.

  **TEETH, revert-tested by reverting.** Removing the block turns FOUR rows red
  (`aMethodReferenceOutsideTheInvokerAllowlistIsDisclosedNotSilent`,
  `theTwoSpellingsAgreeOnEveryShape`, `aProjectImplementorResolvesRatherThanDiscloses`,
  `theRemainingBoundaryIsTheOPAQUECallbackNotTheSpelling`). Each design choice has its OWN
  discriminating row, verified by degrading it: dropping the CHA lookup reddens
  `aProjectImplementorResolvesRatherThanDiscloses`; keying on `samNameOf` reddens
  `referencesThatNameNoUnpinnedJdkSamStayPure`; dropping the `!deferred` gate reddens
  `aReferenceThatEscapesUninvokedIsNotChargedAtItsCreationSite`. That last row and the concrete-and-
  non-functional controls pass in BOTH arms by construction and are NOT claimed to discriminate.

  **Gates, each in a clean shell, from `bin/gates.sh candor-java` rather than from memory:**
  `compileJava`, `test` (984 tests, 0 failures), `test/smoke.sh` (547 passed), `soundness/run.sh 40`
  (40 passed, exit 0), `soundness/reentrancy.sh`, `shadowJar`, `ci/self-gate.sh`,
  `bin/refresh-equiv.sh`, `soundness/run_kotlin.sh` (kotlinc absent — SKIPPED),
  `soundness/dynamic/agent/build.sh` — all OK. `soundness/dynamic/corpus.sh` exits 3 SELFSKIP, and it
  cannot depend on this diff: the failure is `javac` refusing `AsyncNetFs.java:29` (`Thread.ofVirtual`
  on this box's default JDK 17), upstream of any engine invocation. `nativeCompile` fails with
  "native-image wasn't found … isn't a GraalVM distribution" — a GraalVM-absent box, not a finding — so
  the native/jar parity step did not run here.

  **RESIDUALS, stated.** (1) The OPAQUE-callback silence above, still open. (2) A method reference to a
  functional interface OUTSIDE `java/util/function/` + `Runnable` + `Callable` is charged only at an
  ALLOWLISTED invoker (R179/R191's path), not at an arbitrary HOF — matching the lambda arm, which is
  silent there too; closing that means widening `isJdkFunctionalSam` for BOTH arms together. (3) Jar/
  native parity unverified on this box.

- **⚠ SOUNDNESS R191 — a method reference to the SAM of a functional interface the hand-written
  `SAM_OF` table did not list — which is EVERY primitive-specialised `java.util.function` interface —
  read SILENT-PURE.** `isups.forEach(IntSupplier::getAsInt)` and
  `bsups.forEach(BooleanSupplier::getAsBoolean)` were ABSENT from `functions[]` entirely, while the
  lambda twin `isups.forEach(s -> s.getAsInt())` discloses `Unknown` with
  `callback:java.util.function.IntSupplier.getAsInt`. One variable: the spelling. **PUBLISHED, and
  measured on TWO published 0.35.0 artifacts with identical cells — the fat jar AND the native binary
  (`~/.candor/bin/candor-java`, installed from the release).** Ground truth EXECUTED: both spellings
  really write the probe file (three writes, one per arm). `deny Unknown app.Widget.viaIntSupplier`,
  `…viaBoolSupplier` and `…viaIterable` go **exit 0 → 1**; the lambda twin and the already-listed `Supplier::get` sibling
  were 1 on every arm, and blanket `deny Unknown` was 1 on every arm — it passes only INCIDENTALLY, via
  the twin. Scoped `deny Fs` is 0 on every arm including the twin (the effect these carry is `Unknown`,
  not `Fs`), so that cell discriminates nothing here; scoped `deny Unknown` is the one that does.

  **The mechanism is a safety sentence that was true of one consumer and false of the other.**
  `Candor.SAM_OF`'s doc claimed an interface it does not list *"falls through to the CONSERVATIVE branch
  below (charge the whole surface) rather than to silence"*. True of `handoffInvoked`, whose null makes
  `depFnsInvokedByHandoff` charge a handed-off dependency type's whole reported surface. **False of
  `samForwarderTarget`**, added later by R179, where the null leaves `opaqueTaskHandoff`'s `Unknown`
  suppressed — the caller's only other route to a disclosure is `!task.fromIndy`, and an indy always
  sets that. Two consumers, one table, opposite fail directions; the comment was written by the change
  that needed it to be true.

  **The fix is a DENYLIST, not more table entries.** Listing `IntSupplier` and its siblings is the same
  allowlist one row along, silent for the next interface nobody thought of. `Candor.samNameOf` now asks
  an index **derived from the build JDK itself** (`generateJdkSams` in `build.gradle.kts`): every JDK
  interface with exactly one abstract method, computed over the interface *and its super-interfaces*,
  ignoring statics, ignoring the `Object` methods JLS 9.8 lets a functional interface redeclare
  (`Comparator` declares `equals` abstract beside `compare`), and subtracting every signature a
  `default` gives a body to. 732 interfaces, ~10KB gzipped. `SAM_OF` stays for the entries an interface
  index cannot hold (`TimerTask`, commons-io `IOConsumer`) and is unioned, not replaced.

  **A resource rather than a runtime class-file read, for two measured reasons.** A GraalVM native image
  has no `.class` files — the reason `jdk-supertypes.idx.gz` exists — so a runtime `ClassReader` read
  would leave the native binary silent on exactly the references the jar discloses; and one derivation
  executed at build time cannot DRIFT from a second one executed at runtime. One code path, both
  artifacts. `PrimitiveSamForwarderTest` fails if the index is missing or degraded, so a build that
  forgot it cannot pass as fixed.

  **The over-charge controls, and the wider rule this stops short of.** `System.out::println` and
  `String::trim` name CONCRETE bodies and stay pure. `CharSequence::length` names an ABSTRACT one and
  ALSO stays pure — `CharSequence` has three abstract methods, so it is not a functional interface and
  has no SAM. A fix keyed on "the target is `ACC_ABSTRACT`" would charge it over a receiver that is a
  `String` in essentially all real code; fabrication is the direction with no gate behind it.

  **A/B over 395 gradle-cache jars, keyed on EVERY field, 577,836 common rows: ADDED 0, REMOVED 0,
  CHANGED 0 — byte-identical.** That is an OVER-CHARGE control and **it is not evidence of recall**,
  which is said here rather than implied. Instrumented (a counter in the changed branch, because an
  unchanged row is not evidence the new code ran): the corpus contains **24 method references whose SAM
  only the new index answers**, in 14 libraries — `Iterable::iterator` (guava, ant, spring-data),
  `Comparable::compareTo` (commons-lang3), `IntPredicate::test` (assertj, spring-core),
  `Closeable::close`, `PathMatcher::matches`, `Principal::getName` — and **0 of them reach the
  disclosure site**, because none is then handed to a HOF the invoker tables name. So the corpus reaches
  the new lookup and cannot reach the new disclosure; the executed fixtures carry that half.

  **The rule is not scoped to `java.util.function`, and the fixture says so (§A.2 — write the fixture for
  the sibling you were NOT handed).** The row is written about the primitive suppliers; a fix scoped to
  that package would pass every assertion about them and stay silent one package over.
  `iters.forEach(Iterable::iterator)` — the shape the corpus actually contains, in guava, ant and
  spring-data-commons — is silent on the published 0.35.0 by the same mechanism and discloses here,
  measured on both arms and executed.

  **Teeth, revert-tested BY REVERTING.** Restoring the one-line `SAM_OF.get` lookup turns exactly
  `aPrimitiveSpecialisedSamReferenceIsDisclosedNotSilent` red; pointing the loader at an absent resource
  turns that row AND `theJdkSamIndexIsBundledAndAnswersTheInterfacesThisRowIsAbout` red. The other three
  rows pass in BOTH arms by construction and are NOT claimed to discriminate the fix: the lambda-twin
  and already-listed-sibling control, the concrete/multi-abstract over-charge control, and
  `theWholeSurfaceHandoffConsumerIsNotWidenedByThisRow` — which pins that `handoffInvoked` still returns
  null for an unlisted interface, so its whole-surface fallback is untouched. **R183 is a different
  mechanism with the opposite fail direction (widening the invoker tables FABRICATES) and is not touched
  here; `theHofTableBoundaryThisRowDoesNotWiden` still passes.**

- **SOUNDNESS R148 — `soundness/dynamic/corpus.sh` now SELFSKIPs (exit 3) when a corpus entry cannot
  be compiled (missing JDK feature, absent toolchain), instead of reaching `RESULT: CLEAN`, exit 0,
  with that entry's oracle never having run. A genuine confirmed under-report still exits 1, unaffected.

## [0.35.0] — 2026-09-03

- `jbang-catalog.json` points at the v0.35.0 shadow jar (moved after the release exists, so the
  URL it names resolves).

- **⚠ SOUNDNESS R179 — a method reference to a functional interface's own SAM, handed to a higher-order
  function, read SILENT-PURE.** `Optional.ofNullable(task).ifPresent(Runnable::run)`,
  `Stream.of(task).forEach(Runnable::run)`, `queue.forEach(Runnable::run)`, `es.submit(task::run)` and
  `new Thread(task::run)` were ABSENT from the report — while the LAMBDA spelling of the same call,
  `ifPresent(r -> r.run())`, discloses `Unknown` with `callback:java.lang.Runnable.run`. One variable: the
  spelling. **PUBLISHED** — identical on 0.34.0 and on the 0.35.0 candidate. Ground truth EXECUTED: every
  spelling really writes the file. `deny Unknown app.Widget.viaOptional` / `viaStream` / `viaList` all go
  **exit 0 → 1**; the lambda control was already 1 on all three arms, and blanket `deny Unknown` was 1 on
  all three (it passes only INCIDENTALLY, via another method).

  **The mechanism is a comment asserting its own correctness.** `ProvValue.fromIndy` suppresses
  `Candor.opaqueTaskHandoff`'s `Unknown` on the stated ground that a lambda's *"body is edged at
  creation"*. For a reference to a functional interface's own SAM that ground does not exist: the
  `LambdaMetafactory` handle names an ABSTRACT method (`REF_invokeInterface java/lang/Runnable.run:()V`),
  so `handleInvokeDynamic`'s project branch never runs — the owner is `java/lang/Runnable`, not a project
  class — and its external branch finds nothing to classify or inherit. The body that really runs belongs
  to whatever receiver the HOF supplies. The site got neither an edge nor an Unknown. **Not R84**: that is
  the same false premise one site over (`indyLambdaTarget` accepting an abstract PROJECT method-ref for a
  FIELD-BOUND dispatch); it fixed the project branch and left this suppression untouched — §F1 q3 crossed
  with q2.

  **Keyed on the SAM table, not on "is the target abstract", and that choice is a control rather than a
  preference.** `handleTargetConcrete` fails CLOSED for every non-project owner (it can only read
  `ACC_ABSTRACT` off a loaded project class), so reusing it here would call `System.out::println` bodiless
  too and disclose `Unknown` over provably pure code. `Candor.SAM_OF` — the engine's existing authority for
  "this interface method is the abstract SAM a hand-off invokes" — is asked instead, and
  `aConcreteJdkMethodReferenceIsStillPure` is the row that would have caught the wrong fix.

  **Found in real code by the corpus A/B, not by enumeration.** spring-web 5.3.39's
  `StandardServletAsyncWebRequest.onTimeout` and `.onComplete` are literally
  `this.timeoutHandlers.forEach(Runnable::run)` — confirmed from the class file's own `BootstrapMethods`
  table, not from candor's report — and **both are ENTRY POINTS** (servlet `AsyncListener` callbacks), so
  a user's registered timeout handler ran through a method certified pure.

  **A/B over the same 395 gradle-cache jars, isolated from R147 by A/B-ing against a jar built with R147
  and nothing else, 577,790 common rows: ADDED 46, REMOVED 0, CHANGED(wide) 9, CHANGED(inferred) 6 — all
  six are `Unknown` GAINS, zero effects lost on any field.** Two rows changed DIRECTLY (the two spring
  entry points above); four more inherit transitively through the `AsyncListener.onComplete`/`onTimeout`
  CHA fan-out. The 46 ADDED rows are all in that one spring class's nested `LifecyclePrintWriter` /
  `LifecycleHttpServletResponse`, all with `inferred: []` and `overdeclared: ['Unknown']` — the
  pre-existing AS-EFF-002 report rule ("a class that declares a capability stays visible") admitting a
  unit that now carries a class-level effect. They claim nothing new about any method and no `deny` reads
  them.

  **THE BOUNDARY, MEASURED — AND IT LEAVES A DIFFERENT SILENT UNDER-REPORT OPEN, WHICH IS SAID HERE
  RATHER THAN IMPLIED.** This fix corrects `fromIndy`'s false premise. It does NOT widen
  `Rules.SYNC_CALLBACK_INVOKERS` / `FOR_EACH_FAMILY`, the allowlist of higher-order functions known to
  INVOKE their callback. So a HOF outside those tables is still silent in the method-reference spelling:
  `Optional.ofNullable(sup).map(Supplier::get)` reports nothing, while `map(s -> s.get())` discloses.
  **Both arms measured; the asymmetry is real, published, and one HOF over from the trigger.** It belongs
  to a different question — which HOFs invoke, where the allowlist deliberately excludes STORE and LAZY
  sinks — and widening it has its own fabrication risk, so it is filed rather than folded in here.
  `theHofTableBoundaryThisRowDoesNotWiden` pins it, so closing it turns that test red.

  **Teeth, revert-tested BY REVERTING**: 2 of the 6 rows in `SamForwarderHandoffTest` go RED — the
  sync-callback arm and the executor/`Thread` arm. The other four pass in BOTH arms by construction and
  are NOT claimed to discriminate the fix: the lambda-spelling and plain-loop control, the concrete-JDK
  method-ref over-charge control, the bound-project-method-ref resolution control (PART 87's field-stored
  toggle must stay `Fs`, not regress to a disclosure), and the residual above. Fixture names are chosen so
  that **no name is a prefix of another** — the 0.35.0 panel recorded a cell contaminated by scope
  prefix-matching, and a scoped policy here would inherit exactly that.

  The in-code comment beside the fix names the test that proves it (`5dae0ca`, comment only).
- **⚠ SOUNDNESS R147 — a read through a stream handle STORED IN A FIELD was silent; `deny Net` over a
  socket read went exit 1 → 0 on this upgrade until now.** `this.in = sock.getInputStream()` charges
  `Net` in the constructor; `in.read()` in another method charged NOTHING, because the receiver's static
  type is the abstract `java.io.InputStream` and the classifier has no rule for it — so the method that
  actually moves the bytes was reported pure. **PRE-EXISTING AND PUBLISHED**: absent at `2dd1600`, at
  `d8e953c` and at `81f4ceb`. Until `81f4ceb` the surrounding method kept a `Net` that came ENTIRELY from
  the fabricated `get/setSoTimeout` pair — a correct verdict produced by an incorrect mechanism — so
  removing that over-charge UNMASKED this, and the 0.35.0 release panel measured the consequence as a
  **RED→GREEN FLIP on upgrade**. Three arms, one variable, published jar vs release candidate vs this fix,
  on `s.setSoTimeout(100); return in.read();` over a stored socket stream:

  | policy | published 0.34.0 | 0.35.0 candidate | this fix |
  |---|---|---|---|
  | `deny Net SockRead.poll` | 1 | **0** | **1** |
  | `pure SockRead.poll` | 1 | **0** | **1** |
  | `deny Net Unknown SockRead.poll` | 1 | **0** | **1** |
  | `deny Net SockRead.tune` (options only — the correct removal) | 1 | 0 | 0 |
  | `deny Net` (blanket) | 1 | 1 | 1 — passes INCIDENTALLY, via the acquisition in `<init>` |

  Ground truth EXECUTED over real loopback TCP: `poll()` returns byte `65` written by the peer, `tune()`
  moves none.

  **The fix is keyed on the ACQUISITION, not on the socket (§G).** A whole-program pre-pass records, per
  stream field, the effect of what was written into it — asking `Classifier.classify` what the producing
  call *already* charges — so `Socket`/`SSLSocket`/`URLConnection` (Net), `Process` (Exec),
  `Files.newOutputStream`/`new FileInputStream` (Fs) all fall out of ONE rule and none can drift from the
  classifier's own answer at the acquisition site. A field declared with a CONCRETE stream type needed no
  pass at all (`FileInputStream in; in.read()` already emits owner `java/io/FileInputStream`); the blind
  spot was exactly the four abstract `java.io` bases. Static fields and cross-class writes are covered —
  the real-world instance below binds the field from a SUBCLASS. The consuming verbs are
  `Candor.isAbstractStreamIo`'s, reused rather than re-listed, so this and R17 cannot answer "is this a
  stream read" two ways (§F1 q3).

  **A/B over 395 gradle-cache jars, keyed on EVERY field (18 of them), 577,790 common rows:
  ADDED 0, REMOVED 0, CHANGED(wide) 271, CHANGED(inferred) 255 — every one a GAIN (Fs 250, Net 5),
  ZERO effects lost on any field.** The 25 rows that changed DIRECTLY were audited in FULL from `javap`,
  never from candor's own report — four mechanisms, all confirmed real I/O:
  commons-io `LockableFileWriter.write(×5, three jar versions)` (`out = initWriter(File,…)`, which really
  returns an `OutputStreamWriter` over a `FileOutputStream` on that file); commons-compress
  `FileBasedScatterGatherBackingStore.writeOut` (`Files.newOutputStream(target)`); guava and its
  checkerframework shade, `FileBackedOutputStream.write(int)` / `write(byte[],int,int)`
  (`out = new FileOutputStream(temp)` inside `update()`, i.e. a capability that only appears past the
  threshold); and **bsf 2.3.0 `SocketConnection.listen` / `sendPacket`, which is the R147 shape verbatim
  in real third-party code** — `fInputStream = fSocket.getInputStream()` written by the SUBCLASS
  `ClientConnection`, read by the superclass, `deny Net` exit 0 before. The remaining 230 rows are the
  engine's existing CHA propagation of those 25 (`direct` moved on 25, `inferred` on 255); two were
  traced end-to-end and both land on `LockableFileWriter.write`. The corpus therefore REACHES both new
  branches on real code, so this is a RECALL measurement, not a safety-only one.

  **THE BOUNDARY, PINNED RATHER THAN ASSERTED.** Two shapes are deliberately NOT closed and are measured
  as residuals in `StoredStreamProvenanceTest.theTwoResidualsThisRowDoesNotClose`, so closing either turns
  that test red instead of quietly widening the claim: a field bound from a PARAM (the caller's concrete
  stream — the pre-existing external-stream question, answered with `Unknown` today only where the stream
  is an ARGUMENT to a stream-consuming utility, or is an entry point's own param), and a field holding a
  FILTER constructed over an acquisition (`new InputStreamReader(sock.getInputStream())`). `close()` is
  outside `isAbstractStreamIo` and so outside this fix.

  **Teeth, revert-tested BY REVERTING** (`git stash` of `src/main`, suite re-run): 4 of the 7 rows in
  `StoredStreamProvenanceTest` go RED — the socket read/write, the static field, the four-effect
  acquisition sweep, and the branch-merged join. The other three pass in BOTH arms by construction and are
  NOT claimed to discriminate the fix: the socket-option over-charge control, the two residuals, and the
  §E2 row that MEASURES (rather than asserts) the one assumption in the new code — that every
  `SELF_SOURCING_STREAMS` rule is whole-owner, so a synthetic `()V` probe can stand in for the real
  constructor descriptor. The branch-merged row was RED against the first cut of this fix and is why the
  origin rides on the VALUE at the `NEW` rather than being re-derived from `newType` at the store:
  `newType` correctly collapses at a control-flow join, and a store-side re-derivation lost the `Fs` half
  of `net ? sock.getInputStream() : new FileInputStream(f)` in silence.

  The new index is a body-derived whole-program pre-pass output, so it is folded into
  `Refresh.wholeProgramDigest` — R163's reflective guard over `AnalysisContext.inputNames()` requires
  exactly that, and it is the reason this could not be forgotten.

- **SOUNDNESS R155 — `AGENTS.md` never named the effect VOCABULARY.** Nine of the eleven SPEC §1
  effects had zero mentions in candor-java's agent contract, and the embedded `--agents` copy an agent
  actually reads had none either — including `Llm`, which the classifier has policed since ⟨0.13⟩. The
  drift gate could not see it: `test/smoke.sh` pins the repo doc to the embedded copy, so the two drift
  TOGETHER and stay green; nothing pinned either to SPEC §1. candor-spec's new
  `scripts/check_agents_vocabulary.py` derives the vocabulary from SPEC.md's own table and now passes
  for candor-java in both copies (it named candor-java as the only failing engine before this change).

- **⚠ SOUNDNESS R163 — a whole-program pre-pass index built from other classes' BODIES was not in the
  refresh digest.** R151's class, one field over. ⟨0.35⟩ added `fieldLambdaBindings` to
  `AnalysisContext`: `Cha.collectFieldLambdaBindings` walks every method's INSTRUCTIONS to bind each
  functional-interface field to the lambdas/method-refs written into it, and `Cha.fieldBoundImplementors`
  reads it during per-class analyze. So class A's cached delta depends on class B's BODY — exactly what
  `Refresh.wholeProgramDigest` deliberately does not cover structurally — and the field reached that
  digest by no route at all. Unpublished: the defect is post-`v0.34.0`, so no released binary carries it.

  **Reproduced first, executed, one variable.** `Widget.bindSecondary()` goes from a no-op to
  `this.task = Effector::act` — a bound METHOD REFERENCE, chosen so javac emits no new synthetic member
  and `javap -p Widget` is byte-identical either way; `Caller.class`, `Effector.class` and `Main.class`
  are sha256-identical across the two arms, and the programs were RUN (v1 writes nothing, v2 writes the
  witness file through `Caller.go`'s field dispatch). Matrix on the pre-fix HEAD, `pure Caller.go`:

  | arm | exit | reuse | `Caller.go` |
  |---|---|---|---|
  | cold v1 | 0 | 0 of 4 | absent (pure — correct) |
  | cold v2 | 1 | 0 of 4 | `Fs`, `calls:[Effector.act]` |
  | **warm: primed v1, rerun v2** | **0** | **3 of 4** | **absent — report byte-identical to cold v1** |
  | control: primed v2, rerun v2 | 1 | 4 of 4 | `Fs` (ordinary reuse intact) |

  After the fix the warm arm is exit 1, `reused 0 of 4`, byte-identical to cold v2, and the control
  still reuses 4 of 4. `analyzed.digest` is `d7608ec5a5adc4c4` in all four arms, and
  `CANDOR_REFRESH_DEBUG`'s digest-input dump was byte-identical between v1 and v2 with no occurrence of
  `task`, `Effector` or `lambda`.

  **The sweep, not just the instance (§9).** `AnalysisContext.inputNames()` — the engine's own authority
  for the shared-input set — lists 47 fields. Perturbed one at a time against `wholeProgramDigest` on the
  pre-fix build, **exactly one failed to move it: `fieldLambdaBindings`.** The other 26 perturbable
  inputs move the digest; the remaining 20 are excused in writing, in three categories: structure-derived
  (`ALL`, `byName`, `projectClasses`, `subtypeIndex`, `overloadDescs`, `classHash` — the per-class loop
  already hashes the bytes they are functions of), dep-derived memos (`depFnsByOwner`,
  `depFnsByOwnerName`, `depOwnersBySigBuilt` — pure functions of `crossDeps`, folded value-by-value by
  R151), and after-analyze-only (`vocabularySource`, `netPartnersSource`, `unanalyzed`, `excluded`,
  `archives`, `sourceFiles`, `classpathRoots`, `scanRoot`, `outOfScope`, `scannedUnder`, `peekedClasses`
  — written and read by the peek/scope/report-write phases, which run after the analyze loop). R151's
  audit reached the same verdict on the remainder and still missed this one, because it was added in the
  release that audit was run against; a prose audit cannot see a field that appears after it.

  **Teeth, all revert-tested BY REVERTING.** `RefreshFieldLambdaDigestTest` — an end-to-end arm on the
  fixture above (compiled AND executed, with the one-variable and cache-engaged controls), plus a
  reflective arm requiring every name in `AnalysisContext.inputNames()` to be either perturbable-into-the
  -digest or carry a written excuse, so a field added tomorrow is in neither list and fails BY NAME.
  Reverting only the digest fold turns both red, naming `fieldLambdaBindings`.
  **`bin/refresh-equiv.sh` gains a field-binding axis** in the style of R151's `CANDOR_DEPS` one: it
  compiles its own fixture, refuses to pass unless the body change moved a COLD report, the two arms
  differ in exactly one class, and the cache engaged — and it **FAILS against the pre-fix jar** and
  passes against the fixed one. `RefreshBodyIndependenceTest` is structurally blind to this class (it
  runs `prepareScan` over the real bodies in BOTH arms, so every pre-pass output is identical by
  construction); its doc justified that with "those are already in the digest", which was true when
  written and false the moment ⟨0.35⟩ landed. That sentence and `Refresh`'s matching class-doc clause are
  now corrected rather than left standing.

  **COST: none measurable.** guava-33.6.0-jre (1,969 classes), three warm runs each: cache-digest
  14.8/16.8/15.4 ms before vs 12.1/14.4/15.3 ms after, whole warm scan ~1.0 s both, reuse 1,969 of 1,969
  both, reports byte-identical. candor's own `build/classes/java/main` (87 classes): digest 2.3 ms both,
  warm scan 0.26–0.28 s both, reuse 87 of 87 both. The fold is small because the index is: **3 bound
  fields on guava, 1 on candor's own classes** — counted from the digest-input dump, so the cost figure
  is not a zero over a branch that never ran.

- **⚠ SOUNDNESS R151 — a CHAINED DEPENDENCY that kept its key and changed its VALUE was replayed from
  the refresh cache.** `Refresh.wholeProgramDigest` folded in `crossDeps.keySet()` and none of the
  `DepFn` VALUES, while `Candor.inheritDepFn` writes those values — effects, `hosts`/`cmds`/`paths`/
  `tables`, `netClass`, `incomplete`, `unknownWhy` — straight into the per-class accumulators the cache
  stores. The class comment claiming that "a change to … chained dependencies discards the whole cache"
  was false, and `bin/refresh-equiv.sh`, which calls itself "the refresh's entire safety case", never
  perturbed `CANDOR_DEPS` at all. It needs only a warm cache, which is the normal CI configuration.

  **Reproduced on the published 0.34.0 jar**, one variable, app bytecode byte-identical across the two
  arms (`shasum` equal), dep v1 and v2 both compiled and EXECUTED first so the effect was observed
  present and absent (a listener on 127.0.0.1:19151 saw `NO CONNECTION` under v1 and
  `CONNECTION RECEIVED` under v2). Warm cache primed under a dep reporting `['Db']`, rerun under the
  same dep reporting `['Db','Net']`: **exit 0, `no violations`, "reused 1 of 1"**, where the fresh-cache
  and no-cache controls both exit 1 with `['Db','Net']`.

  **Ten axes measured, each on its own fixture, each with its cold and fresh-cache controls**; the six
  marked ⚑ flip a configured gate from exit 1 to exit 0:

  | axis | policy | stale | cold |
  |---|---|---|---|
  | ⚑ `effects` | `deny Net` | 0 | 1 |
  | ⚑ `hosts` | `allow Net a.example.com` | 0 | 1 |
  | ⚑ `paths` | `allow Fs /tmp/alpha` | 0 | 1 |
  | ⚑ `cmds` | `allow Exec ls` | 0 | 1 |
  | ⚑ `tables` | `allow Db users` | 0 | 1 |
  | ⚑ `netClass` / `incomplete` | `allow Net a.example.com` | 0 | 1 |
  | `unknownWhy` | `deny Net Unknown[reflect]` | stale reason class, both directions | |
  | `fn` + `calls` (`depCallsByFn`/`depWhyByFn`) | `deny Net Unknown[reflect]` | same, one hop further | |
  | `stale` (§2.1 distrust) | — | **already caught**, via `depCoveredPkgs` | |

  The boundary: the pre-fix digest DID cover a dep entry appearing or disappearing (the key set); what
  it missed was a value change on an existing key. Every non-final, non-memo `AnalysisContext` field was
  audited against the digest — the remaining uncovered ones are all derived from the scanned class bytes
  (`projectClasses`, `subtypeIndex`, `overloadDescs`, `byName`, `classHash`, `classpathRoots`) or are
  recomputed per run at report-write time (`vocabularySource`, `netPartnersSource`, `outOfScope`), and
  only a shared input read during per-class analyze can go stale in a per-class cache.

  **Fixed** by folding every `DepFn` field, plus the dep call graph, into the digest. The `DepFn`
  rendering is REFLECTIVE over that record's own fields and raises on a type it does not recognise,
  because the hole opened by hand-written omission: four fields were added after the digest was written
  (`unknownWhy` ⟨0.19⟩, `netClass` ⟨0.20⟩, `fn` ⟨0.24⟩, `incomplete` ⟨0.29⟩) and every one escaped it.

  **Corpus A/B**, guava-33.5.0-jre chained into six real third-party jars, refresh on, keyed on fifteen
  fields (not just `inferred`), with hit counters: **45,150 executions of the changed branch** (7,525 per
  consumer, counted from the digest's own `CANDOR_REFRESH_DEBUG` dump). Under an UNCHANGED dep report
  pre-fix and post-fix agree `+0/-0/~0` on all six with identical reuse counts (1666/878/1912/131/704/413)
  — no over-invalidation. Under a dep report perturbed in one field, the post-fix warm scan equals the
  cold scan on all six, while the PRE-FIX warm scan diverges on **3,809 / 2,799 / 1,379 / 523 rows** in
  error_prone_core, dagger-compiler, dagger-spi and google-java-format — **5,825 rows LOST an effect and
  0 gained one**, which is the cardinal sin at corpus scale. caffeine and commons-lang3 join nothing from
  guava, so their rows are a SAFETY measurement only, and are recorded as such.

  **Cost, measured rather than assumed** (guava + hibernate-core chained, 23,624 joined entries, candor's
  own classes as the consumer, three warm runs each): `cache-digest` 218 ms → 269 ms, whole warm scan
  6.79s → 6.88s — against 6.7s that both arms spend just PARSING those dep reports. Reuse stays 87 of 87
  and the reports are byte-identical. With no deps chained, the ordinary agent-loop case, the digest goes
  4.8 ms → 2.5 ms. The refresh is not made worthless; it is not measurably slower.

- **The refresh digest's identity-hash guard was quadratic, and had no test at all.** Sizing R151 showed
  the guard, not the rendering, was the cost: `[\w.$\[;]+@[0-9a-f]{6,8}\b` retries the run from every
  position inside it, so the 15.4 MB the chained entries render to cost **1.19s of a 1.46s digest**.
  Anchored to the start of a run and made possessive it is 0.05s and finds exactly the same thing (a
  leftmost match always began at a run start). `RefreshIdentityHashGuardTest` pins the equivalence on
  seven positives and seven near-misses, and pins the linearity — that last one fails at 1,262 ms against
  the old pattern.

- **`bin/refresh-equiv.sh` gained a `CANDOR_DEPS` axis, and CI gained `bin/refresh-equiv.sh`.** The
  script had no caller anywhere: not `ci.yml`, not `test/smoke.sh`, not any gate. The new arm compiles
  its own two-package fixture and generates both dep reports with the jar under test, then requires the
  perturbation to move a cold report and the cache to have engaged before it will call anything a pass.
  It FAILS against the pre-fix jar (`a CHANGED dependency report was replayed from cache`) and passes
  against this one; the whole script is 4s on this repo's own classes.

- **⚠ SOUNDNESS R130 — one rule, one spelling: THIRTEEN JDK routes to an already-modelled effect were
  silent.** The question came from candor-rust, where `std::fs::` turned out to be the entire filesystem
  rule and every platform module under it read PURE. Re-asked of this engine and answered by
  measurement, not by reading the classifier. Each route below was put in a class of its own with no
  ordinary-spelling call in it, COMPILED AND EXECUTED so the real-world effect was observed, and then
  scanned: every one came back `functions: []`, `excluded: []`, and **exit 0 under all five policy
  forms** — `deny <E>`, `deny Unknown`, `deny <E> Unknown`, scoped `deny <E> <pkg>`, and `pure <pkg>`.
  In every case the control — the ordinary spelling of the same operation, same jar, same compile,
  differing only in the route — charged the effect and exited 1.

  - **`java.nio.file.spi.FileSystemProvider`** — the SPI every `Files.*` method is *defined* as a call
    to, handed to user code by `FileSystems.getDefault().provider()`. A real file, a real directory and
    a real **symlink** created on disk through it, silently. Now whole-owner `Fs` with a tested denylist
    (`getScheme`, `<init>`, and — found by auditing this fix's own corpus diff — `getPath(URI)` and
    `getFileSystem(URI)`, both specified by the SPI as non-I/O).
  - **`java.nio.file.FileSystem`** `getFileStores`/`getRootDirectories`/`newWatchService`/`close` →
    `Fs`. Verb-gated: the type is mostly path algebra.
  - **`java.nio.file.attribute.*AttributeView`** → `Fs`. chmod, chown, utimes, setxattr and the ACL/DOS
    equivalents, through a view received as a PARAMETER — the acquisition (`Files.getFileAttributeView`)
    was charged, but acquisition and mutation routinely live in different methods. A 0400 chmod and a
    `user.candor` xattr were both verified on disk while the scan said nothing.
    Plus `UserPrincipalLookupService.lookupPrincipalByName`.
  - **`java.awt.Desktop.moveToTrash`** → `Fs`. The Desktop rule enumerated the LAUNCH verbs; this is the
    one member that is not a launch — it deletes the named file. The fixture's file really was removed.
  - **`java.lang.Process` and `java.lang.ProcessHandle`** → whole-owner `Exec` with a tested denylist,
    replacing two verb ALLOWLISTS that had each forgotten members: `onExit()` (the async twin of the
    charged `waitFor`), the Java 17 `inputReader()`/`errorReader()`/`outputWriter()`, and
    `allProcesses()`/`children()`/`descendants()`/`parent()`/`of(pid)`, every one of which hands back a
    destroy-capable handle. The fixture really enumerated 807 live OS processes. `exitValue`/`isAlive`/
    `pid`/`toHandle`/`info`/`supportsNormalTermination`/`current`/`<init>` stay pure, each pinned.
  - **`java.util.random.RandomGenerator$*Generator`** → `Rand`. The rule matched the root interface
    exactly, under a comment asserting that the sub-interfaces "extend it" — true of the type system and
    false of bytecode, since the classifier is keyed on the STATIC RECEIVER TYPE. Real entropy drawn
    through `SplittableGenerator`/`JumpableGenerator`/`StreamableGenerator`, silently. Now
    `$`-anchored, so the sibling top-level `RandomGeneratorFactory` stays pure (pinned).
  - **`new InetSocketAddress(String,int)`** → `Net` — it performs the identical resolver lookup the
    already-charged `InetAddress.getByName` exists for. Proven by execution: `localhost` resolved,
    a `.invalid` name came back `isUnresolved()`. Descriptor-gated, so `createUnresolved` and the
    `(InetAddress,int)` / `(int)` forms stay pure. Plus `InetAddress.getHostName` (the REVERSE lookup,
    omitted because it does not look like one), and `Inet4Address`/`Inet6Address`-typed receivers.
  - **`javax.net.ssl.SSLServerSocket`** → `Net` (with a full pure-config carve-out), the acceptor twin of
    the `SSLSocket` carve-in; **`ServerSocketFactory`/`SSLServerSocketFactory.createServerSocket`** →
    `Net`; **`java.net.JarURLConnection`** → `Net`, the fourth URLConnection subclass.
  - **`GregorianCalendar.getInstance()`** → `Clock`. javac emits the QUALIFYING type for a static call.

  **A/B over 395 third-party jars** (gradle cache), PRE built from HEAD `2dd1600` in a clean worktree,
  diffed on **every field** and not just `inferred`: 577,547 common rows, **ADDED 107, REMOVED 0**, and
  **zero losses on any field** (`inferred`, `incomplete`, `declared`, `invisible`, `unknownWhy`,
  `unresolved`, `netClass`) — the movement is entirely in the reporting direction. Gains: Net 180,
  Fs 21, Exec 12, Clock 4, each bucketed by mechanism and ground-truthed from `javap`, never from
  candor's own report. **Hit counters in every changed branch** (an instrumented twin of the shipped
  jar) prove the corpus REACHED 11 of the 14 new branches — clock.calendar 279, exec.process 111,
  net.sockaddr 90, fs.filesystem 61, fs.provider 57, net.gethostname 34, fs.attrview 33, net.jarurl 14,
  net.ssfactory 11, fs.principal 7, net.inetsub 4 — so this is a RECALL measurement, not a safety-only
  one. Three branches (`Desktop.moveToTrash`, the RandomGenerator sub-interfaces, `SSLServerSocket`) got
  **zero corpus hits and are safety-only over this corpus**; each is backed by an executed fixture
  instead. Real code newly reported includes httpcore5's `DefaultAddressResolver.resolve`, okhttp's
  `Util.peerName`, jackson's `InetSocketAddressSerializer`, and IntelliJ's split-mode process tracker.

  The audit **found two fabrications in its own first cut** (`FileSystemProvider.getPath`/
  `getFileSystem`, over-charging four real rows in jetbrains verifier-cli) and one **near-miss**:
  `ServerSocketFactory.createServerSocket` first read as already-covered because the fixture also called
  `ServerSocket.close()`, which is charged — re-run with the bind ALONE, both arms reported
  `functions: []`. A mixed fixture cannot answer this question.

- **⚠ SOUNDNESS R130 follow-up — the over-charge column of that fix: three fabrications it introduced,
  and one silent under-report it sat next to.** An adversarial review of the entry above found three
  members newly charged for effects they do not perform, each absent at `2dd1600`, charged at
  `d8e953c`, and each flipping a `deny <E>` gate from exit 0 to exit 1 on code that performs nothing.
  All three were reproduced before being fixed, with the real-world behaviour EXECUTED.

  - **`FileSystemProvider.getFileAttributeView` was charged `Fs` and performs no I/O.** Executed: on a
    path that does not exist it returns a live `BasicFileAttributeView` and throws nothing, while
    `view.readAttributes()` on that same view throws `NoSuchFileException`. The syscall is in the view,
    and the view's whole surface is already charged by the `*AttributeView` rule, so carving the
    acquisition out loses no capability. **The defect was the audit boundary, not the member:** the two
    carve-outs `d8e953c` shipped (`getPath`, `getFileSystem`) were derived from what its 395-jar corpus
    happened to contain, so the member the corpus lacked was missed by exactly the reasoning that
    produced them. The replacement boundary is the SPI itself — every I/O member of
    `java.nio.file.spi.FileSystemProvider` declares `throws IOException` and **exactly five do not**
    (`<init>`, `getScheme`, `getFileSystem`, `getPath`, `getFileAttributeView`), plus the static
    `installedProviders()`, which is deliberately still charged because it runs a `ServiceLoader` over
    `META-INF/services`. That the discriminator has a counterexample is why the rule stays a denylist:
    JDK 20's `exists(Path,…)` also declares no `IOException` and really does call `checkAccess`, and it
    keeps firing.
  - **The socket-option protocol was charged `Net` and moves no byte, on all six socket owners.**
    Executed on an UNBOUND `SSLServerSocketFactory.getDefault().createServerSocket()`: `setSoTimeout`,
    `setReuseAddress`, `setReceiveBufferSize`, `setPerformancePreferences` and
    `setOption(SO_REUSEADDR)` all succeed and leave it `isBound()==false, getLocalPort()==-1` — a socket
    with no local address cannot have touched the wire — while the getters round-trip what was set. The
    engine had **already** ruled that option access is not network I/O by exempting `getSoTimeout`/
    `getReuseAddress` for many rounds (`getReuseAddress()` is a real `getsockopt`), so charging the
    matching setters answered one syscall class two ways. `d8e953c` made that visible by giving
    `javax.net.ssl.SSLServerSocket` a whole-owner `Net` rule; the asymmetry itself was pre-existing on
    the other five owners.
  - **…and the two ACCEPTOR arms had drifted.** The `SSLServerSocket` list `d8e953c` added carved out
    `getReceiveBufferSize` where the `java.net.ServerSocket` list it was copied from does not, so one
    program got two answers for one operation depending only on the receiver's declared type. Fixed by
    replacing five hand-copied `method.equals(...)` chains with **three predicates defined once** —
    `isPureSocketHandleState`, `isPureSocketOptionAccessor`, `isPureTlsHandshakeConfig` — shared by
    `Socket`, `ServerSocket`, `DatagramSocket`, `MulticastSocket`, `SSLSocket` and `SSLServerSocket`.
    Fixing the TLS acceptor alone would have converged one pair of arms by splitting another. The wire
    boundary (`connect`/`bind`/`accept`/`close`/`getInputStream`/`getOutputStream`/`sendUrgentData`/
    `shutdown*`/`send`/`receive`/`joinGroup`/`leaveGroup`/`disconnect`/`startHandshake`/`getSession`)
    is unchanged and pinned by a 17-member control.
  - **`new GregorianCalendar(TimeZone)` / `(Locale)` / `(TimeZone,Locale)` read the wall clock and were
    certified pure** — the opposite direction, PRE-EXISTING, and one line from the code `d8e953c`
    edited. Missed because the adjacent comment asserts *"ARITY-PRECISE: `new Date(long)` /
    `new GregorianCalendar(y,m,d)` take a value and are pure"*; three valued constructors take a value
    **and** read the clock. Arity was never the discriminator — the argument KIND is: every pure
    `GregorianCalendar` ctor takes only `int`s, every clock-reading one takes only `TimeZone`/`Locale`.
    Executed: two calls 1.1s apart returned millis differing by 1110–1111 through each of the three,
    and by 0 through the `(y,m,d)` control.

  **NOT narrowed, and the measurement is why.** A project class extending `java.lang.Process` is charged
  `Exec` on the INHERITED CONCRETE members it does not override, because the supertype walk in
  `handleMethodInsn` re-classifies them against `java.lang.Process`. On a test double that spawns
  nothing that is a fabrication (`onExit`/`inputReader` go absent → `['Exec']` across the two commits,
  `deny Exec` 0 → 1, on a program whose own output shows zero child processes). Removing the walk would
  be worse: a wrapper over a REAL child reaches its capability through that walk **and through nothing
  else** (`calls: None`, because the JDK body that would call back into the subclass is never scanned),
  so the narrowing would trade a loud over-charge for a silent under-report. Both directions are now
  pinned by tests instead of argued in a comment, and the comment that claimed a user subclass's
  *"own methods are analysed as project code"* — false for inherited concrete members — now says what
  it assumes. The general mechanism is R131. The same shape reaches `FileSystemProvider` (ten concrete
  inheritable members) and `RandomGenerator` (~30 defaults over one abstract `nextLong`);
  `ProcessHandle` is unaffected — its only concrete inheritable member is `default compareTo(Object)`,
  already exempt.

  **A/B — the same 395 third-party jars, three arms in one run, keyed on EVERY field.** The
  `2dd1600 → d8e953c` arm reproduces that fix's published numbers exactly (577,547 common rows, ADDED
  107, REMOVED 0), which is what calibrates the instrument. `d8e953c → HEAD`: **577,536 common, ADDED
  254, REMOVED 118, CHANGED(wide) 1,839** — declared 806, overdeclared 716, undeclared 506, inferred
  382, calls 208, incomplete 82, direct 63, netClass 57. Two mechanisms, not one: **+117 rows gained
  `Clock`** (37 of them with the constructor in their own bytecode, all 37 confirmed by `javap`, zero
  unexplained, across gson, jackson, okhttp, postgresql, joda-time, poi, log4j and 12 more) and +137
  appeared only because their class's field types now declare `Clock`; **−118 rows plus the field-level
  losses** are the socket narrowing and the two `FileSystemProvider` rows.

  **Every removal was audited in FULL from `javap`, never from candor's own report — 146 rows losing
  `Net` or `Fs`: 102 direct with every changed-owner call in the exempt set, 44 explained transitively,
  0 suspicious, 0 unexplained.** Hit counters in an instrumented twin (proven byte-identical to the
  shipped jar over all 395 jars: ADDED 0 REMOVED 0 CHANGED 0) show the corpus reaches every changed
  branch — 400 socket-option hits across 6 owners, 41 `GregorianCalendar` ctor hits, 2
  `getFileAttributeView` hits — so this is a recall measurement. **`SSLServerSocket` itself still gets
  zero corpus hits and remains safety-only, exactly as `d8e953c` recorded.**

  **The near-miss, reported rather than buried.** Removing an over-charge un-masks whatever it was
  accidentally covering. Screening all 146 lost rows for a co-located read/write found 8, and exactly
  **one leaf loses its row with no disclosure at all**: httpcore 4.4.13's
  `BHttpConnectionBase.fillInputBuffer`, which really does read the socket — through
  `SessionInputBufferImpl.fillBuffer` on a plain `java.io.InputStream` stored at bind time. Its `Net`
  came entirely from the `get/setSoTimeout` pair; `SessionInputBufferImpl.fillBuffer` is absent from the
  report at `2dd1600`, at `d8e953c` **and** at HEAD, so the blind spot is socket-STREAM PROVENANCE and
  is not introduced here — it was masked by the fabrication. ~13 rows in that one jar follow it
  transitively (`awaitInput`, `isStale`, `isResponseAvailable`, `BasicConnPool.validate`, …). The other
  seven keep a disclosure (`invisible: ['okio']` on okhttp's `Util.isHealthy`) or keep `Net` from
  another route. The wire boundary in the same jar is untouched: `getSocketInputStream`,
  `getSocketOutputStream`, `close`, `shutdown` and `ensureOpen` all still read `Net`. Filed as its own
  question rather than answered by keeping a known fabrication as accidental coverage.

- **⚠ SPEC ⟨0.35⟩ §4 / conformance PART 87 — A NON-EMPTY CANDIDATE SET IS NOT A COMPLETE ONE, part 1
  of 3 (`a294b86`).** A lambda stored in a field and invoked later was attributed to NOTHING the moment
  the functional interface had any declared implementor. Measured on the PUBLISHED 0.34.0 jar, one
  variable: with zero implementors `App.go` reads `Unknown, unresolved:true,
  callback:java.lang.Runnable.run`; **add ONE pure unrelated `class Repaint implements Runnable` and
  change nothing else, and `App.go` VANISHES from `functions[]` — `deny Unknown` exit 1 → 0.** The engine
  parsed the metafactory (it named the target interface in its own `callback:` detail) and analysed the
  lambda body as its own unit; it simply never registered that body as an implementor. Fixed by
  COMPLETING the candidate set — SPEC ⟨0.35⟩ was written as a disjunction precisely so that the effects
  may flow rather than be hedged, and binding it to `unresolved:true` alone would have outlawed this fix.
  Published-jar A/B on the engine's own 1,636-function corpus: ADDED 0, REMOVED 0, CHANGED 0 — zero blast
  radius, because this source does not contain the shape; the over-charge control (a PURE lambda through
  the identical shape) gains no `Fs`.

- **⚠ PART 87 was HALF-CLOSED: the STATIC and INHERITED field shapes (`5fa3417`).** Two ordinary Java
  spellings of the identical property were still live, both reproducing on published 0.34.0 (they predate
  `a294b86`, so this is not a regression). **Static fields**: `private static Runnable task` — `GETSTATIC`
  was never tagged with `fieldOrigin`, only `GETFIELD` was, and the pass's own doc called that *"inert,
  not wrong"*; measurement said otherwise (`Widget.fire` ABSENT, `deny Unknown` 1 → 0). **Inherited
  fields**: `Base.install`'s `PUTFIELD` names `owner=Base` while `Sub.fire`'s `GETFIELD` of the same
  storage names `owner=Sub` (confirmed with `javap -v`), so the write key and the read's `fieldOrigin`
  never matched and the lookup fell through to the unfixed CHA path (`deny Fs Sub.fire` 1 → 0). Fixed
  with `Cha.fieldKey`, which normalises a field access to its DECLARING class through the same
  resolution-order walk CHA already trusts for methods — one mechanism, not a second hand-rolled walk —
  after an enumeration of nine field-access spellings, each with its own revert-tested fixture. A/B over
  325 real third-party jars vs the published jar: ADDED 2, REMOVED 66, CHANGED 318. **Also closed, and
  also measured rather than assumed:** the pre-existing OVER-CHARGE this vein produces when a field falls
  through to CHA beside exactly one unrelated effectful implementor (a false `deny Fs` on a provably-pure
  lambda, on the published jar too) — closed for a CLEAN write-set, and explicitly **NOT** closed for a
  tainted one, which is recorded in `BACKLOG.md` rather than left standing as a fixed claim. So is the
  larger gap that field provenance does not survive a call through a GETTER at all.

- **⚠ PART 87, part 3: the binding pass read CONTROL FLOW as LINEAR ADJACENCY (`8599ec0`).** The
  field-lambda pass decided whether a `PUTFIELD`/`PUTSTATIC`'s write-set was a clean project lambda by
  inspecting only the single bytecode instruction physically preceding the store. That is a linear check
  answering a dataflow question. `this.x = supplied != null ? supplied : defaultLambda;` — the
  default-or-caller-supplied-callback idiom, shipped by the AWS S3 SDK, HttpCore5, Spring Data Redis and
  Netflix Eureka — compiles to ONE `putfield` fed by TWO merging predecessors, and javac places the
  default arm adjacent, so **an arbitrary caller-supplied callback was recorded as if it could only ever
  be the safe default**: the exact inverse of that method's own documented taint contract. Fixed by
  reusing the engine's existing whole-method dataflow (`Interp.ProvInterpreter` via
  `Candor.cachedProvFrames`), whose `merge` already collapses `lambdaTarget` to null the moment two
  incoming paths disagree — correct and free, since the stream-origin pre-pass shares the same per-method
  memo. 325-jar A/B: of the 386 rows `a294b86`+`5fa3417` had moved off the published value, **42 revert
  exactly to it and 344 stay exactly where they were; zero landed on a third value.**

- **⚠ SOUNDNESS R84 — an ABSTRACT method reference was accepted as a clean lambda body (`a1bbd92`).**
  A CARDINAL SIN introduced by `a294b86` and untouched by both `5fa3417` and `8599ec0`, **caught and
  fixed inside this release, so no published artifact carries it.** `indyLambdaTarget` called a
  `LambdaMetafactory` handle a recognisable project lambda whenever its owner was a project class and its
  tag was `>= H_INVOKEVIRTUAL`, without checking the target was CONCRETE — so `this.op = Shape::render`
  where `Shape.render` has no body bound the field to a phantom method id with zero instructions, and the
  real implementor's effect never reached the caller. Where published 0.34.0 disclosed `Unknown`, the
  intermediate build read certified pure. Fixed by `handleTargetConcrete(Handle)`, which enumerates all
  six MethodHandle kinds — the three that can never be abstract are accepted unconditionally, the two
  that can are walked through `Cha.resolutionOrder` and their `ACC_ABSTRACT` bit read, and an
  unresolvable declaration FAILS CLOSED. "interface" is deliberately not used as a proxy for "abstract":
  a default method is concrete and must still bind, and it has its own control. `deny Unknown` and
  `deny Fs Unknown Main.main` both restored 0 → 1; `deny Fs` 1 → 1 and the pre-existing scoped gap
  `deny Fs Main.main` 0 → 0 untouched. 325-jar A/B isolated by rebuilding a pre-R84 jar: ADDED 3,
  REMOVED 0, CHANGED 93, all in the disclosure direction; the two rows that lost a label were
  ground-truthed from `javap`.

- **⚠ SOUNDNESS R86 — every backward literal walker captured the WRONG ternary branch (`1abc71d`,
  regression teeth in `2dd1600`).** Each instruction-window walker in `Literals.java` bounded its walk at
  a call/jump/NEW/store but never at a control-flow JOIN, so a ternary or switch-expression feeding a
  literal into a call argument had whichever branch sat physically adjacent captured. **That is a
  POSITIVE claim about the wrong destination, not an omission**:
  `new Socket(cond ? "danger.example.net" : "safe-partner.example.com", 443)` with
  `net-partner safe-partner.example.com` configured reported ONLY the safe partner, and
  `deny Net[unknown-host]` exited 0. Fixed with `Literals.joinLabels(mn)` — computed once per method —
  so a merged literal becomes "no literal captured" and takes the existing fail-closed/`incomplete` path
  rather than one chosen by bytecode order. Measured: the repro now reports no hosts and
  `incomplete:["Net"]`, and both `deny Net[unknown-host]` and `deny Net` exit 1; switch-expression was
  confirmed vulnerable pre-fix in BOTH branch orders and fixed in both. Try/catch-via-local and
  loop-carried reassignment were BUILT and measured **already safe** through an unrelated pre-existing
  ambiguity check — the brief's inference that they shared the vulnerable path was wrong, and saying so
  is the point. Every consumer inherits the fix: `Net` host, `Fs` path, `Exec` program head, `Db` tables,
  and the reflection method-name and receiver class.

- **⚠ SOUNDNESS R87 — an entry-point marker without an explicit `@Retention(RUNTIME)` was never seen
  (`1abc71d`).** `Candor.markEntryPoints` matched `Rules.ROOT_ANNOTATIONS` against
  `mn.visibleAnnotations` ONLY. Java's DEFAULT retention is `CLASS`, so a custom lifecycle / scheduler /
  container marker declared without an explicit `@Retention(RUNTIME)` lands in `invisibleAnnotations` and
  was never read. Measured with retention as the only variable: `CLASS` → `entryPoint:false` and
  `candor reachable` answers **0 entry points over a method that genuinely writes a file**; `RUNTIME` →
  correct. `impact` shares the same filter and moved identically (0 downstream entry points pre-fix, 1
  post-fix). **`--policy` scan gates were confirmed UNAFFECTED** — a direct-effect `deny` fires regardless
  of entry-point status — so the ⚠ here is about the `entryPoint` REPORT field and the query verbs that
  read it, not about a gate flip. Fixed with `anyDeclAnnoMatches(visible, invisible, markers)`, which is
  the pattern `anyParamAnnoMatches` was already using one level down (the CDI `@Observes` path always
  checked both lists): two independent implementations of one question that had already drifted, now one
  authority (§F1 q3). Controls measured in all three directions: `CLASS` → now true; `RUNTIME` → still
  true; no marker at all → still false, 0 entry points, no fabrication.

## [0.34.0] — 2026-08-31

- **`jbang-catalog.json` → v0.34.0.** jbang pulls the shadow jar from the release download
  URL, so this pin names an artifact that must already exist; 0.24 shipped a jbang pin to a
  release that did not, and it 404'd for every jbang user.

- **UPGRADING FROM 0.33.1 — re-baselining is not review.** ⟨0.34⟩ is NON-ADDITIVE and this wave
  corrects the classifier in BOTH directions. After regenerating a baseline, **diff it against the
  old one**: effects this release REMOVES will never trip any gate, because `gains` and the baseline
  guard alarm only on effects appearing. A scoped `deny` that went quiet needs eyes, not a re-run.
  Full note, with the measured per-engine numbers and the loud-vs-quiet split, is in the
  [umbrella changelog](https://github.com/tombaldwin/candor/blob/main/CHANGELOG.md).

- **⟨0.33⟩ era markers on permanent prior-floor literals.** `release-preflight [2]` hunts the prior
  floor to catch a bump-miss, and a rung's own ladder comparisons (`spec_predates(spec, "0.33")`)
  reference 0.33 FOREVER by design — so [2] could never go green by fixing anything. Those sites now
  carry a `⟨0.33⟩` marker saying the literal is the RUNG this code names, not a version that bumps.
  Comment-only; no behaviour change.


- **The config-shape sink guard is CORRECT, and four of its six ROUTES had no test that could say so.**
  Tests only — no production source changed and no behaviour changed. Round 4 of the guard-deletion
  sweep, and the third consecutive round to find something at `gateJsonIsAtConfig`, so this one
  enumerated SINKS rather than call sites: every argv spelling that writes a document to an
  operator-named path, driven at an unrelated (non-discovered) `.candor/config`, with each guard on each
  path disarmed in turn to see which route it actually protects.

  MEASURED against the suite as it stood (888 tests) — each mutation applied, recompiled, the full suite
  run, and the real binary driven at the config:

  ```
  route                                       disarm                       binary            888-suite
  R1  --json <cfg>                            refuseJsonAtConfig           EXIT 0, 17→698 B  GREEN  ✗
  R2  --json a --json <cfg>                   dup branch's is-input ask    exit 2, 17→500 B  GREEN  ✗
  R3  --gate-json <cfg>                       refuseGateJsonAtConfig       EXIT 0, 17→ 91 B  1 RED  ✓
  R4  --gate-json a --gate-json <cfg>         gateJsonIsInput's shape arm  exit 2, 17→386 B  1 RED  ✓
  R5  gate --report R --gate-json <cfg>       Query pre-pass, both calls   exit 2, 17→228 B  GREEN  ✗
  R6  gate … --gate-json v --gate-json <cfg>  Query pre-pass, both calls   exit 2, 17→386 B  GREEN  ✗
  ```

  **`--json` is the quieter destroyer than `--gate-json`, and it was the one with no test.** R1 truncates
  the config and exits **0** printing `candor: nothing hidden — every effect sits where its name says it
  should`. R2/R5/R6 destroy at exit 2, which reads as a clean refusal to any caller checking only the
  status — so the assertions are on BYTES, never exit codes.

  Two structural notes worth keeping. The `gate` verb asks the guard TWICE (once for `preGate`, once per
  named sink), so neither call alone is observable — deleting either leaves the other covering it, and
  only a test driving the VERB notices the route losing its guard entirely; the redundancy is fine, its
  invisibility was not. And R2 reaches the shape question through `gateJsonIsInput` rather than
  `refuseJsonAtConfig`, so it is `--json`'s own copy of the arrangement round 3 pinned on `--gate-json`
  — the sibling-route habit, one flag over, for the third time on this key.

  Four route tests added, plus three OVER-CHARGE controls for the shape rule (`config` AND a `.candor`
  parent, never either alone): an ordinary `--json out.json` still exits 0 with a real report; a file
  NAMED `config` outside a `.candor` directory stays permitted; and `.candor/report.json` +
  `.candor/gate.json` — the layout the docs recommend — stays permitted. Each test was watched go red
  with its guard disarmed and green with it restored.

- **`AnalysisContextInputGrowthTest` asserted a property of the list it was handed instead of pinning
  it.** The refresh-split growth check guards a silent under-report on every refresh after the first; the
  test asked `names.size() > 5` and then iterated whatever `inputNames()` returned. MEASURED by
  truncating that method: **46 → 45 fields GREEN, 46 → 10 GREEN**, and 46 → 3 red only because the size
  floor finally tripped — so the check could go 78% blind unnoticed. The set is now spelled out (46
  names, declaration order — load-bearing, because `inputNames()` and `inputSizes()` are index-aligned)
  and asserted by list equality, and the growth probe walks EVERY slot rather than `size() / 2`. Red on
  shrink, on growth, and on reorder.

- **⟨0.34⟩ `ReportCompleteness#absorb` — TWO of the four arms could not be seen, not one.** The arm the
  review named (branch 3, other-side-only) was blind; mutating every arm rather than the one in hand
  found branch 1 (both-sides-empty) blind by the same mechanism. **Every case the class posed set
  `other.predates033 = false`, and the correct answer and a naive AND agree on every input where that
  flag is false** — so both arms were reached only by inputs on which no implementation could disagree.
  The general form: a control must differ from the wrong implementation in the VALUE of the field under
  test, not merely exercise the code path. The class comment claiming its control was "not merely happen
  to agree with a naive AND" asserted the opposite of what it measured, and is corrected. Teeth added for
  both arms, each watched go red with its arm deleted.

- **⚠ `peek-classpath` was the one path-bearing input SPEC §3.3.1 (3) never learned about — three
  defects, all found by asking the A.2 question (what ELSE has this shape?) of the ⟨0.32⟩ key, and all
  previously carrying ZERO tests of any kind** (`grep -r peek-classpath src/test/ test/` returned
  nothing). Every one is the same story: the flag/key was added beside siblings that each already had the
  treatment, and got none of them.
  1. **A declared peek-classpath entry named as a sink was DESTROYED, at exit 0.** `javac` READS those
     jars during the compile-peek, so they are inputs in exactly the sense §3.3.1 (3) means — but
     `runInputs` registered the target, `--policy`, `CANDOR_POLICY`/`BASELINE`/`CONFIG`/`DEPS` and the
     config's `policy`/`baseline`/`deps`, and not this one. MEASURED, target `cls`, `libs/dep.jar` at
     716 bytes, everything else held constant, with the siblings as the control:
     ```
     --policy libs/gate.pol         --json <same path>       → exit 2, intact
     config `deps libs/dep.jar`     --json <same path>       → exit 2, intact
     --peek-classpath libs/dep.jar  --json <same path>       → EXIT 0, jar → a 279-byte report
     --peek-classpath libs/dep.jar  --gate-json <same path>  → EXIT 0, jar → a  91-byte verdict
     config `peek-classpath …`      --json <same path>       → EXIT 0, destroyed
     CANDOR_PEEK_CLASSPATH=…        --json <same path>       → EXIT 0, destroyed
     ```
     Worse than the scan-target case that prompted the guard in the first place: that one exited 2 and
     diagnosed what it had broken. This printed a report summary and returned SUCCESS over the operator's
     destroyed dependency — and the `--gate-json` spelling said "no violations" while doing it. All three
     spellings now register through one helper (`addPeekClasspathInputs`), split on the path separator the
     peek's own consumer splits on, because a guard that enumerates differently from the consumer guards a
     different set of files.
  2. **The arming pre-pass did not know `--peek-classpath` takes a value, so the flag's VALUE became the
     scan TARGET whenever the flag preceded the real one** — and every §3.3.1 guard, including the walk
     that discovers `.candor/config`, was then computed against the wrong tree. MEASURED with identical
     argv tokens and ONLY the flag's position differing, `<root>/.candor/config` declaring a `policy`:
     ```
     candor proj/cls --peek-classpath other/dep.jar --json <that policy>  → exit 2, policy intact
     candor --peek-classpath other/dep.jar proj/cls --json <that policy>  → EXIT 0, policy DESTROYED
     ```
     The pre-pass had walked up from `other/dep.jar`, found no config there, and so never registered the
     policy the run went on to read. This is the "the pre-pass must agree with the parse loop" defect this
     rung already paid for once on `--policy`; the pre-pass now consumes the value token-for-token with
     the parse loop (which refuses a flag-shaped value, so `-` is deliberately NOT value-shaped here).
  3. **A multi-entry `peek-classpath` in `.candor/config` anchored only its FIRST entry.** The key was
     added to `PATH_KEYS` beside `policy`/`baseline`, whose values are ONE path, while the consumer splits
     it on the path separator — so the generic arm resolved the whole joined string as a single filename.
     MEASURED, both keys in the same config, same anchor, same run, only the key differing:
     ```
     deps           => <root>/libs/x.json:<root>/libs/y.json   (both anchored)
     peek-classpath => <root>/libs/a.jar:libs/b.jar            (only the FIRST anchored)
     ```
     Every entry after the first arrived CWD-relative, failed `Files.exists` in the peek setup and was
     dropped with a warning — a checked-in config whose meaning depends on the launch directory, which is
     the one thing anchoring exists to remove. `deps`, the twin, has had the list treatment since it was
     added.

  Nine regressions added (`SinkArmingIntegrityTest` ×7, `ConfigTest` ×2), each proven RED by deleting its
  guard in a throwaway worktree and GREEN on restoration, with the mutations chosen to DISCRIMINATE: the
  argv-agreement row was isolated by a mutation that still registers the value but leaves the token live,
  and it alone goes red there. That mutation run also caught a defect in the FIRST draft of that test —
  its declared jar sat inside the config's own tree, so discovery from the mis-taken target still reached
  the same config and the test stayed green while the others went red. The fixture now puts the jar in a
  sibling tree. Two over-charge controls guard the direction the fix did not intend: a peek classpath
  beside an UNRELATED sink still runs to completion and publishes (a "refuse every run that declares one"
  fix passes every other assertion), and a single-entry config value still resolves exactly as
  `policy`/`baseline` do. Report-level control: candor-java scanned with the pre-fix and post-fix builds
  produces byte-identical reports (296,607 bytes, structurally equal with the build id stripped) — this
  touches sink guarding and config resolution only, no classification.

  `./gradlew test --rerun-tasks`: 888 tests, all green (879 before). `test/smoke.sh`: 547 passed.
  `ci/self-gate.sh` and `soundness/reentrancy.sh`: both OK.

- **Guard-deletion sweep, round 2 — the ~90-candidate inventory the first pass left ANALYSIS-ONLY,
  scoped to `Candor.java`'s dispatch/CHA-fanout machinery and the verdict/completeness chain
  (`Query.java`).** Each candidate was mutated for real in a throwaway worktree — the guard's condition
  forced to its no-op value, never reasoned about from the comment beside it — and run against the full
  local suite (`./gradlew test --rerun-tasks`, `test/smoke.sh`, `ci/self-gate.sh`,
  `soundness/reentrancy.sh`). ~20 guards were tested this way across `virtualDispatch`,
  `untypedDepReceiver`, the `--gate-json` verdict-sink family, and `ReportCompleteness`'s hedge
  predicates; the large majority were already well covered (proven RED on deletion by an existing test,
  several by name in the code's own comments — `CrossScanBoundaryTest`, `ClosedEnumDispatchTest`,
  `ClosedWorldTest`, `PrivateFunctionalParamForwardingTest`, `SoundnessSweepTest`). Four were not, and are
  closed here, each with a regression proven RED on deletion and GREEN on restoration:
  1. **`virtualDispatch`'s `dispatchExempt` (SPEC §4's Object-protocol exemption) had zero coverage of
     its own contribution to the "genuine unresolved dispatch" branch.** A project abstract type that
     redeclares `toString`/`equals`/`hashCode`/`compareTo` abstractly with no visible concrete
     implementor (a value-object base class, or a documentation-only redeclare) fabricated an Unknown the
     spec says must not exist — an over-charge, not a fabrication, which is exactly why it read as safe
     and went unmeasured. New `projectAbstractRedeclareOfObjectProtocolStaysPureWithNoVisibleImpl`
     (`StructuralDispatchTest`).
  2. **The identical exemption's SECOND, independent call site — `untypedDepReceiver`'s own
     `isChaExemptMethod` conjunct, sitting ahead of its documented 5-conjunct list without being one of
     them — had the same zero coverage**, for the one shape that reaches it: a generic `Comparable<T>`
     bridge through a chained-dependency interface (`a.compareTo(b)` erases to INVOKEINTERFACE
     `lib.Store.compareTo(Ljava/lang/Object;)I`). Ordinary `toString`/`equals`/`hashCode` calls never
     reach this code at all — confirmed via `javap` that javac resolves those to
     `invokevirtual java/lang/Object.*` regardless of the receiver's static interface type, so `compareTo`
     is the only member of the set this conjunct-chain can ever see. New
     `comparableBridgeThroughChainedInterfaceStaysPureWithNoVisibleImpl` (`CrossScanBoundaryTest`).
  3. **`refuseGateJsonAtConfig`/`gateJsonIsAtConfig` (SPEC §3.3.1 ⟨0.27⟩, "`.candor/config` is never a
     verdict sink, wherever it is") had zero coverage of its own contribution.** Every existing test
     poses a `.candor/config` this run itself DISCOVERS as an input, which the ordinary input-collision
     guard already catches first — measured by running the real binary both ways before writing the
     fixture. This guard's actual, distinctive job is a `.candor/config` belonging to some OTHER,
     non-discovered directory, named directly: `--gate-json` arms (overwrites) its target unconditionally
     and before any policy is read, so without this guard an unrelated project's config was destroyed on
     the first byte of the run — the exact shape measured live on candor-swift, cited in the method's own
     (previously unverified) javadoc. New `gateJsonSinkNamingAnUnrelatedConfigIsRefusedBytesUnchanged`
     (`SinkArmingIntegrityTest`).
  4. **`ReportCompleteness#absorb`'s ⟨0.34⟩ `unaskedRulesPredates033` merge — used by `containment
     <baseline>`, which reads two report sets — had zero coverage.** Its own javadoc names the exact bug
     a naive `&&` introduces ("a side that contributed NOTHING must not move the merged answer either"),
     and a naive `&&` restored that exact bug: when only ONE side had `unaskedRules` entries, the other
     side's default-`false` flag vetoed a genuinely-explained ("fully pre-⟨0.33⟩") answer into a false
     "not explained" — mislabelling the disclosed CAUSE (this flag by design never moves an exit code).
     New `ReportCompletenessAbsorbTest` (four cases: one side contributing, the other; neither; both).

  `./gradlew test --rerun-tasks`: full suite green, 877 tests (7 new, all independently proven RED on
  their guard's deletion and GREEN on restoration in a throwaway worktree). `test/smoke.sh`: 547 passed.
  `ci/self-gate.sh` and `soundness/reentrancy.sh`: both OK. Runtime unchanged (~1m for `./gradlew test`,
  same as before this sweep) — every fix here restores a guard that was already correct, closing a
  coverage gap on it, not a live defect in the shipped verdict.

  **Left unreached, named rather than silently dropped:** `Candor.java`'s file-set staleness/peek trio
  (`peekExcluded`'s per-class accounting, `undrivableClasses`, the multi-language-sibling withdrawal
  rule) beyond the coverage `FileSetScopeTest`/`UnreadCodeRouteTest` already exercise; `Query.java`'s
  envelope shape-coercion guards; and `Policy.java`'s parser internals entirely (25 candidates the first
  pass named, plus whatever else lives beyond them) — none of these were re-verified by deletion in this
  round.

- **Guard-deletion sweep, round 3 — the two items round 2 named and left unreached first: `Policy.java`'s
  parser, and `gateJsonIsAtConfig`'s OTHER call site.** Same method (mutate the guard for real in a
  throwaway worktree, run `./gradlew test --rerun-tasks` + `test/smoke.sh` + `ci/self-gate.sh` +
  `soundness/reentrancy.sh`, require every non-target test to stay green before trusting the new one).
  1. **`gateJsonIsAtConfig` (SPEC §3.3.1 ⟨0.27⟩) has TWO independent call sites, and round 2 fixed only
     one.** `refuseGateJsonAtConfig` (the single-`--gate-json` path) got
     `gateJsonSinkNamingAnUnrelatedConfigIsRefusedBytesUnchanged` last round; `gateJsonIsInput`'s own `||`
     branch — reached only from the DUPLICATE-`--gate-json` path (`--gate-json a --gate-json b`), which
     asks "is this sink an input" without exiting so the other named sink still gets its answer — had
     never been driven by any fixture. MEASURED: deleting `gateJsonIsAtConfig(gateJson)` from
     `gateJsonIsInput`'s OR chain left the full 878-test suite (and `smoke.sh`) green, and
     `--gate-json verdict.json --gate-json <unrelated>/.candor/config` then wrote the two-sinks refusal
     document straight over the unrelated config — the identical destruction the single-sink guard exists
     to prevent, through the sink-count-two spelling. This is the A.2 shape the corpus brief names
     verbatim: one call site of a guard tested, its sibling not. New
     `duplicateGateJsonSinksStillRefuseAnUnrelatedConfigOneOfTwo` (`SinkArmingIntegrityTest`).
  2. **`Policy.java`'s parser: the `only <A> -> <B> […]` rule kind's OWN malformed-form drop had zero
     coverage**, even though `forbid`'s identically-shaped malformed-arrow drop
     (`forbidRequiresSpacedArrow`) has been pinned for a while. `only` reuses the same
     `t.length >= 4 && t[2].equals("->")` test and the same `warnPolicy` call, but is a separate `case`
     added a whole rung later (⟨0.29⟩) — a distinct call site nothing before this test drove. MEASURED:
     deleting the `warnPolicy` call from the `only` arm (the drop stays silent — no stderr warning, no
     `policyErrors` entry, no `ignored` row in the verdict document; `onlyRules` was already empty either
     way, since the `if` that adds the rule never fired) left the full 879-test suite and `smoke.sh`
     green. A silent drop here is fail-open in the sharpest way this rule kind has: `only`'s entire point
     is to fail SAFE by enumerating what IS permitted, so an operator whose malformed line vanished with
     no trace reads a permission list that is actually no rule at all. New
     `onlyRequiresSpacedArrowAndDropsWithDisclosure` (`PolicyParserTest`).

  `./gradlew test --rerun-tasks`: full suite green, 879 tests (2 new, both independently proven RED on
  their guard's deletion and GREEN on restoration in a throwaway worktree). `test/smoke.sh`: 547 passed.
  `ci/self-gate.sh` and `soundness/reentrancy.sh`: both OK. Runtime unchanged.

  **Left unreached, bounded deliberately (the brief's own scope order put these two first, then said stop
  and report):** `Query.java`'s envelope shape-coercion guards (a consumer that COERCES a
  malformed/unexpected report field rather than refusing it), and `peekExcluded`'s per-class accounting
  internals (`undrivableClasses`, the multi-language-sibling withdrawal rule) beyond
  `FileSetScopeTest`/`UnreadCodeRouteTest`'s existing coverage. Both are named, not silently dropped;
  neither was attempted this round. The rest of `Policy.java`'s parser (the `deny`/`allow` vocabulary
  paths, `checkAllowlist`, `scopeMatches`/`reachesScope`) was read in full and is already covered by
  `PolicyParserTest`/`PolicyVocabularyAnchorTest`/`ScopeExactSuffixTest`/`HelpersTest`/
  `LayerWitnessOrderTest`; the `only` gap above was the one branch of the parser's actual `switch` with no
  fixture reaching it at all.

- **Guard-deletion sweep (systematic, not the usual single-fix follow-up): every early-return,
  `instanceof` gate, and allowlist/denylist membership test on the silent-vs-disclosed boundary in
  `Loader.java`/`AnalysisContext.java`/`Rules.java` was deleted in turn, in a throwaway worktree, to see
  whether anything noticed.** Most did (`declaresItselfIncomplete`/`claimsToHaveJudgedNothing`/
  `hasNoManifest`/`isSidecarName` all go red on deletion — genuinely covered, not just named-alike). Two
  did not, and are closed here; a third confirmed-untested guard (the refresh-split growth detector) also
  gained coverage even though nothing was wrong with it.
  1. **`Rules#isPanacheRepoBase`/`isPanacheEntityBase`'s `!byName.containsKey` fabrication guard had ZERO
     test coverage of its own unique contribution.** The existing lookalike test
     (`PanachePersistenceTest#panacheActiveRecordAndRepositoryInferDb_lookalikeStaysPure`) stayed fully
     green with the guard deleted, because its lookalike class declares CONCRETE bodies for `persist()`/
     `listAll()`, and a completely separate check at the `Candor.java` call site (`ownBody`/
     `!visibleBody`) already saves any project method that has its own body, regardless of whether the
     self-match fired. New `panacheLookalikeAbstractMembersStayPure_noOwnBodyFallbackToRescue` uses
     ABSTRACT members (an interface method with no body anywhere) specifically to remove that fallback
     from the picture: with the guard deleted, a project's own `app.panache.LookalikeEntityBase` and an
     interface extending a project `app.panache.FooRepository` both fabricated `Db` on a call with no
     visible implementor (`[Db, Unknown]` and `[Db]`); with the guard restored, both correctly read the
     honest `Unknown` a CHA-miss deserves, never `Db` and never silently pure. Proven RED on deletion and
     GREEN on restoration in a throwaway worktree before being trusted.
  2. **`Policy#scopeIsExact` (the trailing `::`/`.` exact-segment marker, fixed for a reported field bug
     where `forbid aws -> app` fired 14 times on honest AWS SDK calls because bare `app` prefix-matches
     `application`) had never been exercised by a single test.** A grep of every test file for a scope
     literal ending in `::` or `.` — as opposed to `::` used mid-string as an ordinary segment separator,
     which several tests do use — found zero hits, and replacing the method body with `return false`
     left the entire unit suite, the smoke suite, and `ci/self-gate.sh` fully green: the exact fabrication
     the original fix closed was one silent regression away from reopening with nobody noticing. New
     `ScopeExactSuffixTest` pins both the `::` and `.` forms, the additive control that bare `app` keeps
     its documented prefix behaviour, and that the exact marker binds the scope's LAST segment wherever
     it matches inside a longer name, not only at the tail.
  3. **`AnalysisContext#assertNoInputGrowth` — the refresh-cache split's own correctness detector
     (CANDOR_REFRESH_VERIFY) — had no test calling it directly**, and it only ever runs inside a real scan
     under that env var, over input sizes that never happen to grow under the current field set; the
     detector had never actually been proven to fire. New `AnalysisContextInputGrowthTest` calls it
     directly with a manufactured growth and confirms both that it throws `UnmergeableDelta` and that the
     thrown message NAMES the misclassified field (so a future fix lands on the right accumulator, not a
     slot number), plus the unchanged-sizes control proving the RED comes from the growth, not from
     merely invoking the method.

  Also swept and confirmed genuinely dead (not deleted, reported): `AnalysisContext#outputFields`'s
  empty-reflection-result throw (a real, previously-shipped GraalVM native-image incident — see
  `docs/native-image.md` — but its recovery path can only be exercised under GraalVM native-image, which
  this JVM-only unit suite cannot drive; `native.yml`'s release-time parity check is the gate that
  actually watches it) and the `mergeInto`/`foldValue` unrecognised-accumulator-type throws (every
  current `final` field's value type is one `foldValue` already handles — `EffectSet`, a `Collection`,
  `Integer`, or `String` — so the throw is unreachable under the present field set by construction; its
  entire job is to fire the day a future field breaks that invariant, which cannot be tested without
  first breaking it). A wider single-session sweep of `Candor.java`/`Query.java`/`Policy.java` inventoried
  ~90 further guard candidates on the same boundary (dispatch/CHA-fanout resolution, the file-set
  staleness/peek trio, the `gate --report` verdict-precedence chain, `ReportCompleteness`'s hedge
  predicates, the policy scope/narrowing chain) with a test-coverage proxy per candidate, but did not
  re-verify each by actual deletion — an inventory, not a second closed sweep; see the session notes for
  the full list and which items carry the weakest test evidence.

  `./gradlew test --rerun-tasks`: full suite green (6 new test methods, all independently proven RED on
  their guard's deletion and GREEN on its restoration in a throwaway worktree). `test/smoke.sh`: 547
  passed. `ci/self-gate.sh` and `soundness/reentrancy.sh`: both OK. Runtime unchanged (no production
  behaviour moved — every fix here restores a guard that was already correct, closing a coverage gap on
  it, not a live defect in the shipped verdict).

- ⚠ **CARDINAL SIN, closed: a `CONSTANT_Dynamic` (condy) constant made the calling method vanish from
  the report entirely — not `Unknown`, not `unresolved`, absent.** ASM surfaces a condy `ldc` as an
  `LdcInsnNode` whose `cst` is a `ConstantDynamic` — a DIFFERENT bytecode form from `invokedynamic`
  (`InvokeDynamicInsnNode`) — and the per-instruction dispatch in `Candor#analyze` only ever reached
  `handleInvokeDynamic`. A condy `ldc` fell through every branch with no edge and no effect recorded;
  since absence from `functions[]` means pure (spec §2 rule 3), a method whose only body was a condy
  `ldc` disappeared from the report rather than reading `Unknown`. Reproduced with a hand-built
  bootstrap that genuinely execs a subprocess at resolution time (confirmed with a real
  `defineHiddenClass` + invoke runtime probe): `deny Exec` passed it with "no violations", exit 0,
  `functions: []`, over a class where the exec provably fired.
  The first hypothesis was an over-broad `STRUCTURAL_INDY_BSM` allowlist; a calibration fixture whose
  bootstrap owner is emphatically OUTSIDE that allowlist reproduced the identical silence, disproving
  it — the allowlist check never ran at all, because `handleInvokeDynamic` never fires on a
  `LdcInsnNode`. The real cause is structural, not a classification error.
  Fixed with a new `handleConstantDynamic`, wired into the per-instruction dispatch alongside
  `handleInvokeDynamic`, that reuses the EXACT SAME `STRUCTURAL_INDY_BSM` decision the indy path
  already encodes rather than a second hand-rolled one: a condy whose bootstrap owner is one of the
  JVM's own factories (`java.lang.invoke.ConstantBootstraps` — `nullConstant`, `primitiveClass`,
  `enumConstant`, `getStaticFinal`, `invoke`, `explicitCast`) stays quiet, exactly as already true for
  an equivalent indy; any other bootstrap is opaque and now reads honest `Unknown` (`unknownWhy:
  indy:<owner>`), never silent-pure.
  `javac`/`kotlinc`/`scalac` do not currently emit condy for ordinary source, so this is lower-frequency
  than most findings — but the realistic vector is ASM-based codegen and bytecode obfuscators, some of
  which reach for condy specifically because it hides payloads from analyzers, which is exactly the
  wrong blind spot for candor to have.
  New `ConstantDynamicTest`: the calibration fixture (non-allowlisted bootstrap owner) discloses
  `Unknown` — proven RED against the pre-fix engine by reverting the fix and re-running (1 of 3 tests
  fails, as expected: the other two assert absence of fabrication, which trivially holds when the whole
  path is dead); a genuine structural condy (`ConstantBootstraps.nullConstant`) stays quiet, no
  fabricated `Unknown`; a plain non-condy `ldc` (a String constant) is unaffected. Over-charge control:
  394 real third-party jars from the local Gradle cache (984,953 analyzed units, 482,617 effectful
  functions across 386 non-empty jars) are byte-identical pre/post-fix — condy is genuinely unused by
  mainstream compiled libraries today, so the fix costs nothing on real code.
  Swept for the same class of bug elsewhere: no other ASM node-type pair (raw `ldc`-loaded
  `MethodHandle`/`MethodType` constants, `TABLESWITCH`/`LOOKUPSWITCH`, `TypeInsnNode` opcodes) carries an
  effect-relevant construct that is wired on only one of two representations. One stated residual: a
  `ConstantDynamic` NESTED inside another bootstrap's own `bsmArgs` (an indy's, or now a condy's) is not
  independently visited — only the enclosing call site's bootstrap owner is checked. Sound in the
  common case (a non-structural enclosing bootstrap already fails closed to `Unknown`, which
  over-approximates whatever it nested), but a structural enclosing bootstrap — chiefly
  `ConstantBootstraps.invoke` itself — could in principle carry a nested effectful condy invisibly. Not
  observed in any of the 394 real jars; flagged rather than fixed, to avoid a second hand-rolled
  decision the task this closed was explicitly written to avoid.
  Verified: `./gradlew test --rerun-tasks` (864 tests, 0 failures — 3 new), `test/smoke.sh` (547
  passed), `ci/self-gate.sh`, `soundness/reentrancy.sh`, and `soundness/mutation_probe.sh` (14/14
  caught) all OK.

- **Regression coverage for two undated fixes that shipped with no test that would notice their own
  deletion** (found by review): `a034371`'s peek scope-match cardinal-sin fix touched only
  `AnalysisContext.java`/`Candor.java`/`Loader.java` with no test file — a full revert of that ~470-line
  diff left the suite 855/855 green; `37c9b10`'s `DESCRIPTIVE_NO_POLICY` exit-2 guard was likewise
  invisible to the suite (deleting the check also leaves 855/855 green). Both closed with tests PROVEN to
  fail on the reverted production code (confirmed in a throwaway worktree, not theorised):
  `FileSetScopeTest#aCallerScopedRuleCatchesAnExcludedDeclarationReachedOnlyThroughDispatch` and
  `#aCallerScopedRuleCatchesAMultiReleaseOverrideReachedOnlyThroughAnInScopeCall` reproduce a034371's own
  two named fixtures (source-peek/CHA dispatch onto an uncompiled `EvilDoer implements Doer`, and a
  multi-release override `Caller.invoke()` reaches only through `Widget.work`'s versioned copy), each
  under a CALLER-scoped `deny` rule the pre-fix binary could never match, with an unscoped control proving
  the fixture is genuine and that the widening pass does not double-report once it also reaches the same
  fact. `DescriptiveNoPolicyGuardTest` drives `Query.run` directly against `show`/`map` with `--policy`
  pointed at a nonexistent report — proving the guard fires BEFORE report resolution, not coincidentally
  alongside a file-not-found error — plus a positive control (`whatif`, a real `POLICY_VERB`, must never
  be told `--policy` is unknown) and a membership pin over the full twelve-verb `DESCRIPTIVE_NO_POLICY`
  set. Swept the day's other two commits (`3a84522`, `fee92bd`) the same way — revert the production
  diff only, keep the commit's own tests, run them: both go red (`3a84522`'s
  `recordContractsReenterEffectfulComponentOverride` on a runtime assertion; `fee92bd`'s `HelpersTest`/
  `UnreadCodeRouteTest` at COMPILE TIME, since the fix changed `Query.specPredates`'s signature and the
  `ReportCompleteness` record shape) — clean, no gap found in either. `./gradlew test --rerun-tasks` (861
  tests, 0 failures — 6 new), `test/smoke.sh` (547 passed), `ci/self-gate.sh` and `soundness/reentrancy.sh`
  both OK.

- ⚠ **CARDINAL SIN, closed: a record's compiler-generated `equals`/`hashCode`/`toString` silently
  dropped an effectful component override, all the way up to `main`.** A record's own `equals`/
  `hashCode`/`toString` body is a single `invokedynamic` into `java.lang.runtime.ObjectMethods`
  (JEP 384) — the per-component comparison/combine/format runs INSIDE that bootstrap's machinery at
  runtime, never in bytecode the record's own method owns. `handleInvokeDynamic`'s ObjectMethods branch
  correctly skipped the bootstrap's per-component `H_GETFIELD` handles (they are field descriptors, not
  call targets — feeding one to `methodId` would crash the scan), but skipped them WITHOUT reentering
  the component's own contract method either, so a component whose declared type is a project class with
  an EFFECTFUL `equals`/`hashCode`/`toString` override ran that override with no edge from the record's
  generated method at all. MEASURED: `record Rec(Sneaky s)` where `Sneaky.equals/hashCode/toString` each
  perform `Fs` — `Rec.equals`/`Rec.hashCode`/`Rec.toString` read `inferred: []` (silent-pure), and every
  caller up through a plain `main` that only calls `rec.toString()` read pure too. The exact shape
  already closed for `StringConcatFactory`'s implicit `toString()` reentry (`"x" + obj`), left open for
  records specifically. Fixed by reentering the same contract (`idin.name` — `equals`/`hashCode`/
  `toString`, read directly off the indy's invoked name, matching JEP 384 exactly) on each component's
  declared type, decoded from its `H_GETFIELD` handle's field descriptor (`reentryEdgeByType`, a small
  extraction of `reentryEdge`'s body that takes a declared-type `String` instead of a `ProvValue` — there
  is no stack value to read provenance off at a bootstrap-args site). Two controls, falsified against the
  pre-fix binary: a record with pure components (`String`/`int`/a no-override project class) stays
  entirely pure, no fabrication; the over-charge control — candor-java's own compiled `main`+`test`
  output, and 388 real third-party jars pulled from the local Maven/Gradle caches — is BYTE-IDENTICAL
  pre/post-fix except ONE (`error_prone_core-2.50.0.jar`, reproduced twice to rule out a run-to-run
  flake also seen and ruled out on a second jar in the same sweep): 113 newly-surfaced record-contract
  methods there, every one landing on `inferred: []` with an honest `invisible: ["com.google.common.
  collect"]` disclosure rather than a fabricated effect — a Guava-typed record component whose contract
  methods are outside the classifier's coverage, previously invisible by omission (⇒ an unflagged purity
  claim per §2 rule 3), now honestly flagged incomplete instead. New regression pair in
  `SoundnessSweepTest` (`recordContractsReenterEffectfulComponentOverride` /
  `recordWithPureComponentsStaysPure`); the former fails against the pre-fix engine with exactly the
  silent-pure `[]` this entry describes. `./gradlew test --rerun-tasks` (855 tests, 0 failures),
  `test/smoke.sh` (547 passed), `soundness/run.sh` (400 seeds, 0 failed), `ci/self-gate.sh` and
  `soundness/reentrancy.sh` all pass with the fix in place.

- **`soundness/mutation_probe.sh` (the weekly meta-check that its own soundness battery still CATCHES
  known bug classes) had silently stopped verifying 4 of its 14 curated mutations** — a prior refactor
  (the P7 `Candor.java` decomposition) re-indented the guards `exec_pb`/`cha_edges`/`cb_unknown`/
  `deferred` target (one renamed `ctx()` to a plain `ctx` parameter), moving each mutation's exact-text
  anchor off the source. The harness's own `apply_patch` correctly refused to guess and reported
  `PATCH-ERROR`, but the run loop's `continue` on that path never added the mutation to `blindspots`, so
  the script's exit code (`[ "${#blindspots[@]}" -eq 0 ]`) stayed 0 — `soundness-weekly.yml` reported
  GREEN while a quarter of the battery's teeth had gone unverified with nothing on any channel saying so.
  (The underlying guards themselves were confirmed still intact throughout, via the passing 400-seed
  fuzzer run and the other probes — this was a test-harness gap, not a live regression.) Fixed both
  halves: re-anchored the four mutations to the current source (`exec_pb` also needed retargeting, not
  just reindenting — its rule was itself upgraded from an allowlist to a whole-owner-with-denylist stance
  since the mutation was written, so the old anchor text no longer exists at all), and made a
  PATCH-ERROR or BUILD-FAIL add to `blindspots` like a MISSED mutation does, since either means the
  probe it names was never actually exercised this run. Detection rate confirmed 14/14 after the fix
  (was silently 10/14).

- ⚠ **CARDINAL SIN, closed, reproduced TWICE with distinct artifact types: a peek finding was
  scope-matched ONLY against the excluded declaration's own qualified name, so a policy rule scoped to
  the IN-SCOPE CALLER that reaches it could never match, and the effect was never disclosed.**
  BACKLOG.md "FOUR-WAY CARDINAL SIN — a peek finding is scope-matched against the WRONG ENTITY":
  `peekHits` tested `Policy.scopeMatches(fn, r.scope())` where `fn` was always the peeked declaration's
  own name; the caller's own effect set was never re-unioned and java's real CHA was never wired to the
  peek, so `deny Net RunnerCaller` could never fire on an effect the excluded declaration alone carries.
  Two reproductions, both `exit 0`/`"no violations"` on the pre-fix binary under a caller-scoped rule
  where the identical tree under an UNSCOPED rule already named the excluded declaration directly:
  (1) source-peek — an in-scope `Doer` interface, an in-scope `RunnerCaller.invoke(Doer d)` dispatching
  through it, an uncompiled `EvilDoer implements Doer` performing `Net` (genuine `source-without-class`)
  — `deny Net RunnerCaller` passed clean, `deny Net` named `EvilDoer.work` directly; (2) a multi-release
  jar — base `Widget.work` pure, `META-INF/versions/17/Widget.class` performs `Net`, `Caller.invoke()`
  calls it — `deny Net Caller` passed clean, `deny Net` named `Widget.work` directly.
  Fixed by adding a UNION re-scan (`applyDispatchWidening`, called once per peek arm): a scratch tree
  copies the primary's own compiled output (the CONTEXT) plus the excluded material — for the
  multi-release arm, the OVERRIDE'S classes land at their BASE package path and REPLACE the context's
  own copy there, exactly the class a JVM of that version actually runs — and THE SAME `runScan` entry
  point every other peek arm already uses resolves CHA over the union. The primary's own callgraph
  cannot answer this alone: it was built before the excluded declaration was visible, so for the
  dispatch case it holds no edge into it at all (that absence is the whole content of the exclusion);
  only a fresh CHA resolution that can see both sides at once discovers the new edge. Every in-scope
  (`judged`) function's union effect set is diffed against this run's own finalized primary result;
  effects present only in the union are new BECAUSE OF the exclusion and must surface. Where the
  responsible excluded declaration can be named with confidence — a call edge the caller's own
  (union-resolved) edges reach, landing in a peeked declaration whose own widened effects explain the
  new hit, and exactly one such candidate — the finding is attributed THERE, matching how a direct scope
  hit is already attributed. Where it cannot be (no such edge, or more than one candidate), the finding
  is disclosed against the in-scope caller under `dispatch-widened` — candor-swift's name for the same
  concept (`7378f4f`), reused deliberately rather than inventing a second one; neither has a SPEC clause
  yet. A judged qual that IS ITSELF one of the peeked/excluded declarations (the multi-release case,
  where the override shares the base's own qualified name) is never treated as a widening candidate —
  it IS the exclusion, not a caller reaching one, and the direct arm above already reports it; getting
  this wrong self-attributed a spurious duplicate `dispatch-widened` copy of the SAME finding. A caller
  several hops up a call chain (`main` → `invoke` → the peeked declaration) is suppressed once a more
  precise site further down the SAME chain already accounts for the same new effect, so a long chain
  produces ONE finding rather than one per hop.
  Five controls, falsified against the pre-fix binary: both fixtures now `exit 2` naming the excluded
  declaration directly (`EvilDoer.work`, `Widget.work`); the UNSCOPED control for each still names the
  same declaration, merged into ONE entry rather than two (`mergeOrAppendOOS`, by (fn, path), keeping
  the first reason string — matching candor-swift's own dedup control); the finding names the excluded
  declaration, not the in-scope caller, in every attributable case; an ordinary scan with no exclusions
  and a separate excluded-file-nothing-calls fixture are BYTE-IDENTICAL, report and stderr modulo the
  output filename, to the pre-fix binary (git-stashed and rebuilt for the comparison). `./gradlew test
  --rerun-tasks` (853 tests, 0 failures), `test/smoke.sh` (547 passed), `ci/self-gate.sh` and
  `soundness/reentrancy.sh` all pass; candor-java's own repo root under `deny Net`/`deny Exec` completes
  in ~2s with the widening pass live (5 archives peeked), no observable regression against the peek's
  existing 120s deadline.

- **Lower severity, reported and fixed alongside the cardinal sin above: the source-peek's compile
  classpath was the literal scan-root path rather than resolved per-package, so a repo-root scan with a
  nested `build/classes` made the peek's own `javac` fail to resolve symbols** — MEASURED: an excluded
  `EvilDoer implements Doer` failed with "cannot find symbol: variable Doer" on exactly the ordinary
  Gradle/Maven shape (`build/classes/java/main` nested under the scanned root) this exclusion class
  exists for, and the class stayed `peeked: false` (INCOMPLETE, not silent — but that failure mode
  RENDERS THE SOURCE-PEEK ARM INERT on the tree shape a repo-root scan usually has, meaning fixture (1)
  above was rarely exercised in practice before this fix). Fixed by recording, per compiled class, the
  DIRECTORY it was actually found under (`Loader#collectClasses`, stripping the class's own
  internal-name suffix off its file path — `AnalysisContext#classpathRoots`) and adding every such root
  to the peek's compile classpath, alongside the literal scan-root path rather than instead of it (a
  flat layout with no nested build directory still needs the latter). Confirmed on a fixture with
  `<root>/src/main/java` + `<root>/build/classes` + an excluded source under `<root>/src/test/java`: the
  class went from `peeked: false` (compile failure) to `peeked: true` with no other change to the tree.

- **⚠ `--policy` is now a usage error (exit 2) on twelve descriptive/comparative verbs that never
  honoured it: `show`/`where`/`callers`/`map`/`diff`/`containment`/`reachable`/`path`/`impact`/
  `blindspots`/`tour`/`rewire`.** BACKLOG "candor-java: `--policy` is ACCEPTED and silently ignored on
  every descriptive verb": the shared arg parser accepted `--policy <file>` on every verb (the §3.3.1
  grammar line requires that), but these twelve never forwarded it into `AnalysisState.ctx().denyRules`
  — verified at HEAD, `show`/`where`/`blindspots`/… produced BYTE-IDENTICAL output with and without
  `--policy`, no diagnostic either way. None of §3.1's pinned JSON shapes for these verbs carries a
  policy-derived field (checked each one against SPEC.md, not assumed), so there is nothing for
  `--policy` to do here — the same shape `gains` already carries and already refuses with its own
  message. This applies the identical ⟨0.18⟩ rule ("a not-applicable flag is an exit-2 error, never a
  silent swallow") to its eleven siblings, naming `gate --report`/`whatif`/`fix`/`fix-gate`/`unverified`
  as the policy-relative alternatives. **Control, falsified against the pre-fix binary**: every verb
  that already threads `--policy` (`gains`, `whatif`, `fix`, `fix-gate`, `unverified`, `gate`) is
  byte-identical pre- and post-fix, with and without `--policy`; every one of the twelve newly-rejecting
  verbs is byte-identical to the pre-fix binary when `--policy` is ABSENT (only the `--policy`-present
  case changes, from a silent wrong answer to a loud refusal). **Four-engine sweep** (read-only; those
  repos are owned by other agents, reported not fixed): candor-rust and candor-ts have the IDENTICAL
  accept-and-drop bug on the same eleven descriptive verbs — rust's own `diff`/`rewire` already reject
  loud (the pattern this fix follows), ts's `gains` already rejects but `diff` does not (ts has no
  `rewire`); candor-swift exposes only `tour`/`path`/`gains` of this set and already rejects `--policy`
  on all three (an unrecognised flag) — swift was already conformant on its narrower surface.

- **R58 (candor-spec SOUNDNESS.md) measured and CLOSED: separate-file annotation-processor codegen
  (Dagger/Room/AutoValue/MapStruct-style) is sound, not merely unmeasured.** Built and scanned a real
  `dagger-compiler` 2.51.1 fixture — a `@Provides` method doing a genuine filesystem write, exposed
  through generated `AppModule_ProvideLoggerFactory` + `DaggerAppComponent$AppComponentImpl` classes
  landing in the same `build/classes/java/main` the README tells users to point candor-java at.
  `Loader.java` has no annotation-processor concept and does not need one: the generated classes were
  analysed like any other bytecode, the effect propagated through every generated hop with the exact
  filesystem path preserved end to end, and reached the user's own calling code identically whether
  called directly or through the generated component (`Main.main`'s `paths` carried both the
  hand-written and the Dagger-mediated write). `deny Fs` still exited 1 in an ISOLATED tree where the
  *only* reachable violation ran entirely through generated code — no gate-evasion gap. No over-charge
  either: a sibling generated method not on the effectful path (`Builder.build()`, the plain `create()`
  factory) stayed pure, so this is call-graph precision, not a blanket "generated code is suspect"
  charge. Pinned as a standing regression, `AnnotationProcessorCodegenTest` — reproduces the confirmed
  generated-code SHAPE as plain compiled fixtures (no Dagger test dependency needed, since the
  classifier has no annotation-processor concept for a real one to exercise differently).

- **⟨0.34⟩ ITEM 1: the ⟨0.33⟩ cross-policy refusal names its actual cause — message-only, no verdict or
  wire-format change.** The ⟨0.33⟩ sentence ("this report's peek was bounded by a deny set that does not
  cover N rule(s) of this policy") is true of a ≥⟨0.33⟩ producer that genuinely scanned under a different
  deny set, and misleading of a report that predates ⟨0.33⟩ entirely — such a producer never had a
  `scannedUnder` key to hold ANY deny set in, so "does not cover" reads as "chose a different policy"
  where the truth is "could not yet record one". Both places this engine computes the cause (`gate
  --report`'s stderr and the descriptive verbs' shared `ReportCompleteness` hedge, via the ONE
  `Query.unaskedRules` helper both routes already shared) now check the report's own envelope
  `candor.spec` (new `Query.specPredates`, compared on the major.minor ladder rather than lexicographically
  — `"0.9"` vs `"0.33"` inverts under a plain string compare) and swap in a sentence naming the real cause
  and the remedy ("re-scan with a 0.33+ engine under THE SAME policy") whenever EVERY report that
  contributed to the cause predates the rung. A single ≥⟨0.33⟩ contributor keeps the original sentence,
  because for that report the narrower deny set is real. The version licenses a REMEDY, never a verdict —
  SPEC ⟨0.34⟩ ruled a version floor out explicitly, since a pre-⟨0.33⟩ producer's peek was still bounded by
  SOME policy nobody here can see, so refusing is correct either way the age falls. `candor-scan`'s own
  `--policy` route cannot raise this cause at all by construction (`scannedUnder` always covers its own
  run's policy, and `Candor.scanGateFacts` always publishes an empty `unaskedRules`), so §3.1 byte-equality
  was never at risk. No new `--gate-json`/`whatif --json` key: this route carries no wire key for the cause
  today, only a stderr/stdout sentence. Two existing `UnreadCodeRouteTest` fixtures paired a pre-⟨0.33⟩
  `spec` with a `scannedUnder` key no real engine at that spec could have written; the fixture helper now
  ties the two together instead of leaving them to coincidentally pass. FOUND, NOT FIXED (pre-existing,
  out of scope for this rung): `--policy` on the descriptive verbs (`show`/`where`/`callers`/`map`/`diff`/
  `blindspots`/`tour`/`impact`/`path`/`reachable`/`containment`) is accepted syntactically but never
  forwarded into the deny-rule state those verbs' completeness hedge reads, so the cause (old or new
  wording) is structurally unreachable through that prose channel today — pinned directly against
  `ReportCompleteness.printNote` rather than through the CLI.

## [0.33.1] — 2026-08-27

- **`jbang-catalog.json` moves to 0.33.1 — the tag AND the asset filename, which are two edits, not
  one.** Until the pin moves the release is inert for every jbang user: `jbang
  candor@tombaldwin/candor-java` resolves the `script-ref` URL, so it keeps fetching the 0.33.0 jar
  however much is published. Bumping only the tag and leaving the filename (or the reverse) produces a
  URL that 404s rather than one that serves the old build — which is why `release-verify.sh` RESOLVES
  this URL instead of matching the string it contains.

- **`ci.yml` gains `workflow_dispatch`; `native.yml`'s release-upload step no longer needs the
  `release` event to fire.** Audit of the family's recovery gap after the 0.33.0 cut's Actions stall
  (three tag-triggered runs across three repos created, never expanded into jobs, `updated_at` equal
  to `created_at` two hours on — neither cancellable, 409 "has not been queued yet", nor rerunnable).
  `native.yml` already had `workflow_dispatch` and was used to recover, but went GREEN while silently
  skipping the binary upload: its `Upload to release` step read `if: github.event_name == 'release'`,
  and a manual dispatch's event is `workflow_dispatch` even when run against the release tag. It now
  also fires when `github.ref` is a tag (`startsWith(github.ref, 'refs/tags/')`), which the recovery
  dispatch is and an ordinary `main`/PR run never is; `Upload as workflow artifact` keeps the exact
  complement so nothing double-uploads. `ci.yml` had no `workflow_dispatch` at all — added so a
  stalled push/PR run can be re-triggered without an empty commit.

- **⚠ `native.yml`'s recovery dispatch above depended on the operator picking the tag ref, and had no
  guard if they didn't.** Code review found the natural mistake: right after a cut, `main`'s tip and the
  release tag are the same commit, and the ref dropdown defaults to `main`. Dispatching against it built,
  tested and smoked the binary — all green — and then silently skipped the upload, the exact bug the
  `workflow_dispatch` recovery path exists to fix; `release-preflight [10]` keys on `headSha` alone, so
  that green run would have satisfied the release gate as evidence `native` passed with no binary
  uploaded. The job now refuses outright, first step, when `workflow_dispatch` is not against a tag ref,
  naming the fix (select the tag in the ref dropdown). Two further dispatch-only hazards are now also
  refused rather than accepted: dispatching against a tag with no Release yet (which would CREATE one,
  non-draft, via `softprops/action-gh-release`'s default) and dispatching against a tag that already
  carries the asset being built (which would silently OVERWRITE it — `overwrite_files: true` is that
  action's default — with a non-reproducible rebuild, the signature of the wrong tag having been picked).

- **⚠ CARDINAL SIN — `new T().load()` read silent-pure when `T` inherits `load()` from a chained
  DEPENDENCY superclass without overriding it.** `T extends lib.Base` (no override), `CANDOR_DEPS`
  pointing at `lib`'s own report, `lib.Base.load()` doing real filesystem I/O: `new T().load()`
  vanished from `functions` entirely — no effect, no Unknown, no disclosure — while the identical call
  through a **parameter**-typed receiver (`void run(T t){ t.load(); }`) and through the dependency
  class directly (`new Base().load()`) both correctly read `Fs`. Root cause: `virtualDispatch`'s
  provably-monomorphic-receiver fast path (2026-07-09, `5383b9ce`) returned `true` — skip CHA, Unknown,
  **and cross-dep** — as soon as the receiver resolved locally, even when `monomorphicTarget` found no
  concrete impl in `T`'s own chain. That unconditionally skipped `crossDepJoin`'s `nearestDepFn` walk,
  added over two weeks later (2026-07-26, `a5b0a416`) for exactly this "inherited method from a
  dependency supertype" shape — the two fixes were never exercised together, and
  `CrossScanBoundaryTest` only ever drove the parameter-receiver form of the shape. The fast path now
  only returns early when `monomorphicTarget` names a concrete local impl; otherwise it falls through
  to `crossDepJoin` unchanged. Two new regression tests
  (`aMonomorphicNewReceiverOfAnInheritedDependencyMethodIsCharged`,
  `aMonomorphicNewReceiverThatDOESOverrideStillTakesTheFastPath`) pin both directions — the first fails
  on the pre-fix build, the second proves the fast-path optimisation itself is untouched. A 35-jar
  real-world corpus (16 + 19 third-party jars, no chained deps) is byte-identical before/after; a
  second, independently-constructed real-dependency fixture (a project class inheriting
  `org.apache.commons.net.SocketClient.connect` without overriding it) reproduces the same red→green.

## [0.33.0] — 2026-08-26

- **Cross-repo pins move to 0.33.0.** Until they do the release is inert: `candor update` fetches
  `releases/download/v$ENGINE_PIN_*`, `cargo install --version`, and `npx candor-ts@$ENGINE_PIN_TS`,
  so brew, jbang, `adopt/` and both IDE plugins keep serving the previous line however many
  artifacts are published. `release.sh` step 7 refuses to cut the umbrella until `ENGINE_PIN`
  names this version, because the brew tarball carries the pin.

- **MIGRATION — ⟨0.33⟩ IS NOT ADDITIVE, and the cost is measured, not estimated.** If you gate a
  **STORED** report that a pre-0.33 engine produced — committed to a repo, cached between CI jobs, or
  published by a dependency and gated downstream — expect exit 2. Measured over **32 real third-party
  projects, 67 reports, 402 report×policy pairs, all four engines**, published **0.32.1** binaries as
  the producer against **0.33** HEAD as the consumer: **202 of the 265 pairs that pass today — 76.2% —
  flip to exit 2** with the policy unchanged. It is deterministic rather than statistical: a report
  carrying any `peeked: true` class refuses **202 of 202**, a report carrying none passes **63 of 63**,
  and **26 of the 32 projects** have at least one.

  **THE REMEDY: re-scan with a 0.33 engine under the SAME policy the gate applies** — not merely *a*
  policy, which is the loose reading this rung exists to close. It discharges the cost in full:
  **265 of 265** pairs green again, no residual tax and nothing to suppress. A pipeline that scans and
  gates in ONE run under ONE policy is **unaffected** — producer and consumer are the same run, so
  `P ⊆ P` holds by construction. Nor is legitimate narrowing over-charged: **62 pairs** whose
  producer's deny set genuinely covers the gate's took **0 refusals**, and over the full cross-policy
  sweep of **918 gates**, **529 refuse correctly and none fails open**.

  **The operators this hits are the ones who followed ⟨0.32⟩'s own remedy** — *scan with the policy* —
  because that is exactly what puts a `peeked: true` class into a report. They migrated one rung ago
  and are being asked to migrate again, for a hole that remedy did not close. The wording was the
  defect and the wording is the fix. It fails **CLOSED**.

- **`diff` carried NO completeness reader at all — SOUNDNESS.md R54, closed.** `diff` answered
  `{baseline_version, engine_version, changes: []}` with no caveat on either channel over a report
  declaring an unread `excluded` class, filed rather than fixed alongside the `callers`/`impact`/`path`
  rung below because it reads TWO locators that fail in OPPOSITE directions: an unread unit in the
  CURRENT tree can hide a real gain from `changes`, while one in the BASELINE tree can make a
  longstanding effect read as newly gained. A bare `incomplete: true` cannot say which side was partial,
  so this reuses `gains`' own PREFIXED shape (`incomplete` + `baselineIncomplete`) rather than a fourth
  spelling — `gains` already discloses both sides of the identical two-locator shape. MEASURED at HEAD
  before this fix:

  ```
  diff cur.json base.json --json   {"baseline_version":…,"engine_version":…,"changes":[…]}  exit 1  no caveat
  ```

  over a report whose `excluded` names one class with `peeked: false`. Both channels now carry the
  hedge, disclosed per side (`CURRENT`/`BASELINE`, never combined into one sentence — see `diffNote`),
  and the human channel withdraws its determined negative ("no effect changes") under a hedge rather
  than leaving it standing beside the note. `diff` is descriptive (no `ok`, no exit-code obligation), so
  neither the gain-ratchet exit nor `gain`'s own computation moves. Healthy output is byte-identical,
  diffed against the pre-change jar on both channels over an intact pair. `receipt` (SOUNDNESS.md R55) is
  rust-only and has no candor-java verb to close.

- **⚠ ⟨0.33⟩ `scannedUnder`: a report now records the deny set its peek was BOUNDED BY, and
  `gate --report` refuses when that set does not cover the policy being applied.** `excluded[].peeked:
  true` is true only relative to the producer's deny set — ⟨0.29⟩ bounds the peek to effects that policy
  DENIES — so a class read under `deny Net` says nothing about `Exec` in those same files. Measured on
  this engine at 0.32.1, over a tree whose excluded source runs `Runtime.exec("id")`:

      candor <tree> --policy 'deny Net'  --json A   -> exit 0, `peeked: true`, `outOfScope: []`
      candor <tree> --policy 'deny Exec'            -> exit 2      (there IS an Exec out there)
      candor gate --report A --policy 'deny Exec'   -> exit 0, `no violations`      <- the fail-open

  It survives every ⟨0.32⟩ control because the class really WAS read, and it is the SUPPLY-CHAIN route.

  PRODUCER: the envelope carries `scannedUnder: { "deny": [ … ] }` under exactly `outOfScope`'s emission
  rule — present iff a policy was configured AND honoured, absent otherwise — holding the rules in the
  canonical EXPANDED form the peek matched with (`Policy.canonicalDenyRule`, the same string
  `ruleUpgrade` quotes back to an operator). CONSUMER: `gate --report` refuses at exit 2 with
  `ok: false, incomplete: true` when its own expanded deny set is not a subset of the report's, over a
  report carrying any `peeked: true` class, naming the rules that went unasked. **A REPORT THIS ENGINE
  WROTE WITHOUT `scannedUnder` NOW FAILS CLOSED where a class came back `peeked: true`** — the same
  non-additive shape ⟨0.32⟩ took, with an exact remedy: re-scan under the gate's own policy.

  Both carve-outs are STRUCTURAL rather than spelled twice: an empty consumer rule set is a subset of
  everything (so a policy with no `deny`/`pure` never fires, and neither does a descriptive verb), and a
  report with nothing peeked never fires (analysed code's effect sets are policy-independent). The
  ⟨0.24⟩ advisory verbs reach it through the SAME helper the gate calls, so `fix-gate --strict` and
  `unverified --strict` cannot be less pessimistic than the gate over the same bytes — the relation that
  shipped broken four-way one rung ago. §3.1 route equality holds by construction: on `scan --policy P`
  the producer and consumer are one run, so `P ⊆ P` and the scan route's verdict is byte-unchanged.
  Conformance PART 69; falsified against a producer-only build, where the four assertion cells go RED
  and all eight controls stay green.

- **`jbang-catalog.json`'s description is now in the doc spec-claim gate, and the gate reads two more
  spellings.** The catalog description is a contract claim with its own distribution channel — it is
  what `jbang candor@tombaldwin/candor-java` and the catalog listing show — and nothing read it. The
  claim grammar also widened from `spec` + one to FOUR of `[-: "]` to one to EIGHT of `[-: "*)\]]`, so
  an ALIGNED envelope column (`"spec":    "0.32"`, six separators) and a markdown-linked version
  (`[candor-spec](…) 0.32`) are visible; both were live in shipped documents in this family. `BSPEC` is
  still derived from the binary and the control fixture now discriminates the wide grammar from the
  narrow one. `src/main/resources/AGENTS.md` needs no entry — `cmp -s` already pins it byte-for-byte to
  the root doc, so it is derived rather than a second literal.

- **The native build and its parity gate now run on `main` and on pull requests, not only on
  `release: published`.** A gate positioned after the irreversible step grades the release; it does not
  guard it. On v0.32.0 this gate did exactly its job — it caught the native image reporting an empty
  scan at exit 0 and refused to upload the binaries — but it fired only once v0.32.0 was public, so the
  repair cost a second family cut (0.32.1, five engines republished for a one-engine fix). Running the
  same build on `main` costs 2m47s (linux-x64) / 3m40s (macos-arm64) in parallel on free public-repo
  runners, so no schedule or dispatch-only positioning is warranted. No `paths:` filter: the ⟨0.32⟩
  defect was a *missing resource file*, and a path filter that failed to name that directory would skip
  precisely the gate that catches it. `release: published` still builds and still checks — the upload is
  now the only release-only step, because it is the only one that cannot happen before there is a
  release to upload to. Non-release runs keep the binary as a workflow artifact.

## [0.32.1] — 2026-08-25

- **jbang pinned to v0.32.1** — tag and asset filename together, since a tag-only bump names a jar that does not exist.

This patch exists to produce the two native binaries v0.32.0 could not. The spec is unchanged (0.32);
nothing in the jar's analysis moved.

- **⚠ The v0.32.0 NATIVE binary answered `0 functions reach effects` over a tree the jar found 210 in —
  a false all-clear, exit 0, silent.** ⟨0.32⟩'s refresh overlay derives its accumulator set from
  `AnalysisContext.class.getDeclaredFields()`, the `final`-means-output inversion that makes a new field
  merged-by-default. **`getDeclaredFields()` does not fail when reflection metadata is missing; it
  returns a zero-length array** — measured on GraalVM CE 21.0.2, 5 fields on the JVM and 0 in a
  `--no-fallback` image, no exception. So `mergeInto`'s loop ran zero times, every class's per-class
  delta was dropped, and the binary reported nothing while looking entirely healthy. Measured at
  4bb3bb8 on `build/classes/java/main`, same commit both legs:

  ```
  native  wrote 0   entries    0 functions,  0 classes   analyzed.count 0      coverage absent   exit 0
  jar     wrote 542 entries  210 functions, 17 classes   analyzed.count 1329   coverage present  exit 0
  ```

  `mergeInto`'s existing refusal covers an accumulator whose TYPE it does not recognise; it cannot cover
  one that was never enumerated, because a loop over nothing throws nothing. Fixed both ways:
  `AnalysisContext` is registered for reflection
  (`META-INF/native-image/io.poly.candor/candor-java/reflect-config.json`), **and `outputFields()` now
  refuses an empty field set** rather than merging nothing — a broken instrument must not be
  indistinguishable from an empty delta. `runScan` asks once, before the first class is analysed, so the
  failure is one sentence carrying its remedy instead of 542 swallowed ones. Verified by rebuilding the
  image *without* the config: exit 1, the diagnostic, and the ⟨0.28⟩ arming stub left in place so the
  verdict reads INCOMPLETE. With the config, native and jar reports are byte-identical again — envelope
  and both sidecars.

  **No published artifact carries this.** It is native-image-only, and the native binaries were never
  published: `native.yml`'s parity gate failed the build, which is exactly what it is for, so
  `candor-linux-x64` and `candor-macos-arm64` are simply absent from the v0.32.0 release. The jar, the
  jbang catalog entry and every JVM route are unaffected — the jar leg is the one that was right.

- **The parity gate compared only `functions[]`, and an equality gate passes on two empty documents.**
  Both learned from the failure above: it moved `functions` to 0 *and* `analyzed.count` 1329 → 0 *and*
  removed `coverage`, so a divergence confined to `analyzed`, `excluded`, `outOfScope` or `netPartners`
  — keys a consumer's verdict reads — would have passed. `native.yml` now compares the **whole
  envelope**, **refuses to run vacuously** (the jar leg must be shown to have found something before its
  agreement with native is allowed to mean anything), names the differing keys in the log instead of
  printing `functions[] differ`, and checks the jar glob matched exactly one artifact.

## [0.32.0] — 2026-08-25

- **jbang catalog pinned to v0.32.0** — the release tag and the asset filename both, since
  the script-ref names the jar by name and a tag-only bump pins a URL that 404s.

- **`callers`, `impact` and `path` carried NO completeness reader at all — the SILENT half of the same
  class, closed in the three engines that ship them.** ⟨0.28⟩ widened SPEC §2's re-disclosure MUST to
  *"any verb whose output could be read as a NEGATIVE FINDING about the code — a verdict, an empty
  result set, or a zero count"*, enumerated six verbs, and skipped these three; the ⟨0.32⟩ unread-class
  cause then made the gap fire on nearly every no-policy report. MEASURED at HEAD over a report whose
  `excluded` names one class with `peeked: false`, on a three-method chain:

  ```
  callers app.svc.wrapper --json  {"of":[…],"direct":["app.web.top"],"transitive":[…]}  exit 0  no caveat
  impact  app.svc.wrapper --json  {"fn":…,"affectedCount":1,"affected":[…],…}           exit 0  no caveat
  path    app.web.top Fs  --json  {"fn":…,"effect":"Fs","path":[…3 steps…]}             exit 0  no caveat
  ```

  — and nothing on the human channel either, while `where` and `reachable` read the same bytes through
  the same class and hedged. Reproduced identically in candor-rust and candor-ts, and on candor-ts's MCP
  tools, where the reader is an agent with no follow-up question available to it. An empty `direct`
  reads as *nothing calls this*, an `affectedCount: 0` as *safe to edit*, an empty `path` as *this
  method does not reach that effect*.

  Where `show`/`map` OVER-hedged (the caveat replaced the data, ruled the other way in the entry below),
  these three UNDER-hedged. **The remedy is the mechanism already in this file, not a fourth spelling:**
  all three documents have a FIXED key set at their root, so nothing nests and no reserved-key collision
  can arise — they take `ReportCompleteness.writeJson` on the machine channel and `printNote` on the
  human one, exactly as `where` does. All three of `path`'s emit sites are covered, including the two
  that answer an EMPTY chain, and the prose arms withdraw their determined negatives under a hedge
  (*"nothing in this codebase calls it"*, *"not on a runtime path"*) rather than leaving the calm
  sentence standing under the note.

  **The boundary does not move.** The trigger is `mustHedge()` — a disclosure — and `isIncomplete` with
  every exit computed from it is untouched, so `gate`/`gate --report` and
  `unverified`/`fix-gate`/`whatif`/`fix` under `--strict` still REFUSE over these same bytes (⟨0.24⟩;
  conformance PARTs 62 and 67). Healthy output is byte-identical, diffed against the pre-change jar on
  all three verbs and both channels.

- **`show` and `map` returned the WARNING INSTEAD OF THE ANSWER — the ⟨0.32⟩ descriptive hedge, ruled
  the other way and closed four-way.** ⟨0.28⟩ Rung A tells a verb *whose pinned shape cannot carry the
  caveat* to emit the CAVEAT DOCUMENT **instead of** its result document, and yesterday's rung armed
  that substitution on the unread-exclusion-class cause. MEASURED on a two-function crate with one
  `tests/` dir (`excluded: [{class: "non-library-target", peeked: false}]`), and reproduced in every
  engine that ships these verbs:

  ```
  show <fn> --json   ->  {"incomplete": true}      exit 0    the rows are GONE
  map       --json   ->  {"incomplete": true}      exit 0    the map is GONE
  ```

  That is approximately every no-policy scan of a crate with `tests/`, `benches/`, `examples/` or a
  `build.rs`, and of a single-file TS scan with unparsed siblings — and through candor-ts's MCP tools
  `candor_show`/`candor_map` handed the same document to an AGENT, on the edit-time channel that cannot
  ask a follow-up question.

  **RETURN THE DATA AND THE WARNING; DO NOT REPLACE THE DATA WITH THE WARNING.** Rung A's wording was
  written when the trigger was a manifest a scan had FAILED to produce — there was little result to
  lose. It is wrong once the trigger is ordinary: `show` and `map` are DESCRIPTIVE, they certify
  nothing, so there is no claim for a pessimism rule to protect and withholding the answer buys no
  soundness. The same codebase already answers this way one verb over — `gains --json` keeps its gained
  set and adds `incomplete: true` beside it — and the descriptive verbs are now consistent with it.

  **THE BOUNDARY IS WHETHER THE VERB ANSWERS `ok`, AND IT IS NOW STATED IN A COMMENT IN ALL FOUR
  ENGINES.** `gate`/`gate --report`, and `unverified`/`fix-gate`/`whatif`/`fix` under `--strict`, answer
  `ok`: they still REFUSE over these same bytes (exit 2, `ok` false on the gate and OMITTED on the
  advisory siblings), which ⟨0.24⟩ requires and conformance PARTs 62 and 67 pin. Getting the boundary
  wrong in that direction re-opens the cardinal sin, so the controls for it were written FIRST and
  confirmed green before anything moved.

  **THE SHAPE: THE RESULT NESTS, THE CAVEAT SITS AT THE ROOT.** `show` hedging is
  `{"functions": [ … ], "incomplete": true, …}`; `map` hedging is `{"modules": { … }, "incomplete":
  true, …}`. Every property Rung A cited for its own shape still holds — healthy output is untouched,
  the root type change stays LOUD (a consumer doing `for (const x of doc)` over `show` still gets a
  TypeError, not a silent zero-iteration loop), and no reserved-key convention is needed. Nesting
  `map`'s USER NAMESPACE one level down *removes* the collision the ruling deferred rather than
  re-opening it: a module literally named `incomplete` is a key of `modules`, the boolean is a key of
  the root, and neither can displace the other. Relative to the shape it replaces the change is purely
  ADDITIVE: a consumer that already handles today's hedge sees one more key.

  **CONTROLS, WRITTEN FIRST AND BOTH DIRECTIONS ASSERTED**, because the safe-looking empty value passes
  a presence check while deleting the feature: the certifying verbs still refuse over an unread class
  (exit 2, `ok` withheld); a report with nothing unread produces a document BYTE-IDENTICAL to the
  pre-change binary's on both verbs, measured by diff; the hedge still appears when it should; and the
  restored answer is asserted by ROW COUNT and NAME, not by key presence.

  GATES: ./gradlew test (834 tests, 0 failed); test/smoke.sh (546 passed, 0 failed). Conformance was
  NOT run — candor-spec is under concurrent edit.

- ⚠ **A verdict row could not say WHICH unit it was about — the ⟨0.32⟩ identity clause, closed.**
  SPEC §2: *"a verdict row MUST carry enough identity for a consumer to tell two units apart… the sort
  key MUST include that identity."* MEASURED, `gate --report` over two reports whose members both define
  `go` and both violate `deny Exec` — two BYTE-IDENTICAL rows:

  ```
  { "rule": "AS-EFF-006", "fn": "go", "effects": ["Exec"], "detail": "`go` performs { Exec } …" },
  { "rule": "AS-EFF-006", "fn": "go", "effects": ["Exec"], "detail": "`go` performs { Exec } …" }
  ```

  A reader cannot tell two broken members from one listed twice, and a consumer that fingerprints on
  name alone — candor's own SARIF action did — hides one finding behind the other.

  Every row now carries `hash` — §2.2's join key, this engine's `owner/name(desc)ret` — **BESIDE `fn`,
  never instead of it**: §2.2 already binds a consumer to join a row back to its entry BY HASH, and the
  NAME is what a policy scope matches, so substituting the qualified form would silently stop every
  scoped rule matching. `GateInput` gains a `hash` map beside `display` rather than the row reading
  identity off the KEY, because the two routes disagree about what the key IS (the report route keys by
  `hash`, the scan route by the bare name) — reading it off the key would make the two routes emit
  different values for one unit, a §3.1 break no single-route test could see. The report route copies
  the producer's `hash` verbatim; the scan route reads the SAME `AnalysisContext.hashOf` map
  `ReportWriter` writes into each entry.

  **THE SORT KEY NEEDED NOTHING HERE, and that is worth recording** because candor-rust and candor-swift
  both had to add one. `GateInput.inDisplayOrder` already sorts by display name **then by the KEY**, and
  on the report route the key IS the hash — so the twins order `a#go`, `b#go` whichever order the
  reports are read in (measured, with the file stems reversed on disk). The scan route gates one
  analysis world, where a name is a unit and there are no twins to break.

  **NOT ADDITIVE, stated plainly:** a new key on the violation record means a verdict document is no
  longer byte-identical to a pre-⟨0.32⟩ one. `SchemaShapeTest`'s exact-key-set pin is the evidence and
  moved with it. Everything that can be additive is: every pre-existing key keeps its name, position and
  value; `hash` is OMITTED when the producer has none to give (a hand-authored report, which §3.1 says
  this verb serves) — ⟨0.26⟩'s *cannot answer*, never a fabricated id — and the AS-EFF-001/002/003
  conformance codes, whose subject is a CLASS rather than a unit, keep their exact row through the
  original `diag` (the new `diagUnit` is a separate method for precisely that reason). Route
  byte-equality re-measured on a real scan-then-gate pipeline: identical. Conformance PART 68 pins it
  four-way.

- **The ⟨0.32⟩ descriptive hedge: this engine was the only one that had it, and it was RIGHT.** Over a
  report whose `excluded` names a class with `peeked: false`, `tour` here hedged and named the class
  while candor-rust, candor-ts and candor-swift all printed the bare *"nothing hidden — every effect
  sits where its name says it should"* at exit 0. **Ruled 2026-08-24; the other three have been brought
  here** and the argument is now recorded in a comment in all four engines so it is not re-litigated:
  the hedge is a DISCLOSURE, not a verdict (⟨0.24⟩'s advisory pessimism MUST binds verbs that answer
  `ok`, and `tour` answers none), and what binds it is §2 ⟨0.28⟩ plus §3.1 ⟨0.18⟩, which already forbids
  that exact sentence over a ≥⅓-Unknown graph. No behaviour change here; `ReportCompleteness.mustHedge`
  gains the ruling and one **filed, measured** over-hedge in the other direction: this engine reaches
  `unpeeked` through the unconditional `incomplete()`, so `fix-gate --policy <forbid-only>` answers
  `incomplete: true` where candor-rust and candor-swift CLEAR the list (⟨0.32⟩ fires only when the
  policy in force holds a deny rule). A false disclosure in the safe direction, and a separate clause.

- ⚠ **`gate --report` certified code nobody had read, where `scan --policy` over the same tree refused —
  the ⟨0.32⟩ route split, closed.** Verified fail-open:

  ```
  <tree: compiled com/x/Ok.class + an UNCOMPILED com/x/Deploy.java calling Runtime.exec("id")>
  candor <tree> --policy 'deny Exec'                 -> exit 2   (correct)
  candor <tree> --json nop.json                        (NO policy)
  candor gate --report nop.json --policy 'deny Exec'  -> exit 0   `no violations`
  ```

  **Mechanism: the rule was gated on the PRODUCER'S HISTORY instead of on the question being asked now.**
  The whole unread-code rule sat behind `envObj.has("outOfScope")` — "was that scan asked a policy
  question?" ⟨0.29⟩ OMITS `outOfScope` when the producing scan carried no policy, and that same report
  carries `excluded[].peeked: false` on every class for the very same reason (the peek short-circuits
  when nothing is denied), so a report written by a bare `candor <tree> --json out.json` skipped the rule
  in exactly the case it exists for. The producer's silence about the QUESTION was read as an answer
  about the CODE.

  **The rule, now stated once and applied on both routes:** a class the producing scan did not READ
  licenses nothing, and whether that matters is decided by the policy in force NOW. `peeked: false` does
  have two causes — "opened it and failed" and "never asked" — but from a REPORT they are
  indistinguishable and leave the identical hole: that code's effects are absent from `functions` because
  nothing looked, and ⟨0.21⟩ licenses a purity claim only over units the scan actually judged. `excluded`
  is MANDATORY from ⟨0.29⟩ (SPEC §2.2), so an ABSENT `excluded` still means what ⟨0.26⟩ says it means —
  a pre-⟨0.29⟩ producer that cannot answer — and still certifies. The carve-out is about the QUESTION:
  only a `deny`/`pure` rule's answer depends on code outside the scan's scope, so the condition is "this
  policy holds a deny rule", read off the RULE LIST and never off a set of effect names (`pure` is a
  `Deny` with an empty effect set; flattened to names it names nothing, which cost this engine a
  four-way false all-clear once already).

- **Found beside it, the same split in the opposite direction: the scan route's verdict DOCUMENT and its
  own EXIT disagreed.** The exit arm asked `!denyRules.isEmpty()`; `scanGateFacts` — which feeds
  `incomplete`/`ok` in `--gate-json` — recorded the unread classes with no condition at all. Measured: a
  `forbid`-only policy over a tree with an uncompiled source wrote **`"ok": false, "incomplete": true` AT
  EXIT 0**. The exit was right, the document was the over-charge, and only a machine reading the JSON
  could see it. One predicate (`Candor.unreadClasses`) now feeds both halves, and `gate --report` applies
  the identical condition once to its own accumulated value rather than at its exit arm.

- **`excluded` joins the strictly-read §2 signature keys.** Present-but-unparseable was silently coerced
  to the empty list — the claim "this scan excluded nothing", the safe-LOOKING value, which deletes the
  rule. A non-array `excluded`, a non-object member, and a non-boolean `judgedElsewhere` now each impeach
  the document (exit 2) naming the key. `judgedElsewhere` mattered most: Gson's `getAsBoolean` COERCES,
  so the STRING `"true"` came back `true` and carved out a class no producer had exempted — the fail-open
  reading of the one key here that can delete a refusal. An exclusion entry with no `class` name still
  counts as unread rather than being dropped for want of a label.

  **Corpus A/B — 933 jars** (371 in the Gradle module cache + 562 in an exploded production war) **× 3
  policies × both routes, before and after**, plus a 22 088-method repo root and its compiled output:

  - **124 of 2 799 gate pairs newly refuse (0 → 2)**, every one of them over a report the producing scan
    wrote without a policy. That is the rung, not a side effect — the repair is one flag and the message
    names it. 0 scan-route exits moved.
  - **0 over-charges and 0 misses across all 2 799 pairs**: exit 2 holds *iff* the report names a
    non-peeked, non-`judgedElsewhere` class. The 967 pairs with a real violation still exit 1 — a
    violation dominates INCOMPLETE.
  - Hand-checked (jackson-core 2.18.3, jackson-databind 2.18.3, ehcache 3.8.1, the field-case repo root):
    every newly-refusing class is real unread code — `META-INF/versions/*.class` overrides the base-class
    walk skips, a nested `sizeof-agent.jar`, 9 stale sources and 3 uncompiled ones — and re-scanning WITH
    the policy flips `peeked` to `true` and yields a definite answer.
  - The over-charge control that matters most, on the repo root: its **564 `build-output-archive`
    exclusions carry `judgedElsewhere: true` and are correctly NOT charged**, while the three classes
    beside them are.
  - §3.1 route equality re-measured on 181 artifacts × 4 policies: **708 of 724 verdict pairs byte-equal,
    724 of 724 exits identical**. The 16 that differ are byte-identical before and after this change — a
    pre-existing divergence on the zero-readable-files target, where the scan route emits a REFUSAL
    document and the gate route an INCOMPLETE verdict. Untouched here.

- ⚠ **…and the bullet above hardened `judgedElsewhere` while leaving `peeked`, one field up, coercing.
  A STRING deleted the unread-code refusal outright.** Same report, same policy, only the value's TYPE
  changed:

  ```
  "peeked": false    ->  gate --report exits 2   {"ok":false,…,"incomplete":true}   correct
  "peeked": "true"   ->  gate --report exits 0   {"ok":true,"violations":[]}        refusal DELETED
  ```

  Four-way on those bytes: **java 0, rust 2, ts 2, swift 2** — java the only engine that coerced.
  `getAsBoolean` on a JSON string is `Boolean.parseBoolean`, so only a STRING is fail-open; `1`, `0` and
  `null` coerce to `false` and refused anyway, for the wrong reason. `peeked` now gets the identical
  treatment its neighbour got — a non-boolean impeaches the document (exit 2) naming the key — and the
  comment that called `judgedElsewhere` "the ONE key here that can DELETE a refusal" is corrected, since
  writing that down is part of why nothing looked one line up. A genuine `true` still certifies, a
  genuine `false` still refuses by the UNREAD arm, and an ABSENT `peeked` is still NOT peeked.

- ⚠ **The sweep that followed it: every remaining coercing read of a §2 key on the gate and query paths.**
  Gson's accessors CONVERT rather than fail, and every default they fall back to is the SAFE-LOOKING
  value — an empty `inferred` is a purity claim, an empty `unanalyzed` is "there is no unanalyzed code",
  a `false` flag is a positive statement. Each row MEASURED on the previous build, one policy
  (`deny Exec`), one value's type changed:

  ```
  "inferred": "Exec" / null / [7]     exit 1 -> 0   the violator reads PURE
  "interfaceUnion": "true"            exit 1 -> 0   an ordinary function exempted as a ⟨0.23⟩ CHA union
  "fn": { }                           exit 1 -> 0   coerced to "", the entry silently dropped
  "unanalyzed": [ 123 ]               exit 2 -> 0   a NON-EMPTY manifest of unread code read as empty
  ```

  One rule now, stated once per reader: **ABSENT takes the default (⟨0.26⟩'s cannot-answer, which must
  survive), PRESENT-BUT-NOT-§2's-SHAPE impeaches the document.** It covers `ReportJson.parseEntries`
  (`fn`, `unitKind`; the booleans `entryPoint`/`unresolved`/`interfaceUnion`; and every string-array key
  — `inferred`, `direct`, `declared`, `undeclared`, `overdeclared`, `invisible`, `unknownWhy`, `calls`,
  `fs`, `hosts`, `cmds`, `paths`, `tables`, `netClass`, `incomplete` — list AND members) and
  `Query.readEnvelope`'s member/field reads (`unanalyzed[]` and its `path`/`reason`, `outOfScope[]`'s
  `fn`/`path`/`class`/`reason`/`effects`, and `netPartners`'s `config`/`hosts` plus its both-or-neither
  key set). A JSON null is CORRUPT rather than absent here: it is not one of §2's shapes, and `Loader`
  has always read `"inferred": null` on the chained-dep route as UNTRUSTED — the same key trusted on one
  route and not the other is how the two drift. The tolerance that REMAINS is about NAMES, never shapes:
  `unitKind: "some-future-kind"` still answers, `unitKind: { }` refuses.

  **Complete for those readers, and that is a CHECKABLE claim rather than "the ones we found."** All four
  instances above were found because they MOVED AN EXIT CODE — a biased sample of exactly the wrong kind,
  because the readers are SHARED and a key with no exit-code consequence sits behind the identical
  coercion where no exit-driven search will ever reach it. `unitKind`, 14 of the 15 array keys,
  `entryPoint`, `unresolved` and four of `outOfScope`'s five fields were all in that position after the
  sweep: the reader was fixed and nothing asserted it for them. `everyKeyTheSharedReadersServeTakesTheRule`
  now enumerates `parseEntries`'s own argument list, so a key added to one of these readers without a row
  makes the claim false. It is NOT a claim about every §2 key everywhere — the `Loader` dep route,
  `Refresh` and the sidecar readers are out of scope, for the reasons below.

  **The pattern, for the next one:** every top-level shape check on these keys had landed and every
  MEMBER and FIELD read under it kept coercing. `outOfScope` and `excluded` impeached a non-object
  member; `unanalyzed`, the sibling written first, skipped it. List what the general path does, then diff
  every carved-out branch against it.

  **AND NOT ONE KEY FURTHER — INCLUDING ONE BACKED OUT OF THIS CHANGE.** SPEC §2 draws the line at the
  key's ROLE, and its DECORATION side is a ruling too — `loc`, and `hash` on a single-report route,
  "carry no claim a verdict reads … refusing there drops a hedge to be strict about ornament". Those keep
  their tolerant read, pinned by a row that a refuse-everything build fails. The first draft of this
  sweep ALSO hardened `excluded[].class`, and that was wrong: nothing DECIDES on that token (the rule
  reads the producer's `peeked` flag and never the name — keying on the name would gate another engine's
  report differently from the engine that wrote it), and it reaches stderr and the hedge sentence, never
  the verdict document. Refusing there would have been a fail-CLOSED regression shipped inside a
  fail-open repair. It now WITHHOLDS and answers — a non-string is labelled `(unnamed exclusion class)`
  rather than rendering a name no producer wrote (`"class": 123` used to print a class called `123`) —
  and `anUnreadableExclusionClassNameIsWithheldRatherThanRefused` records why, so the next sweep does not
  repeat it. Deliberately left, with reasons: `analyzed.count`'s `getAsInt` (the
  TRUST decision is `Loader.claimsToHaveJudgedNothing`, which already hedges on a non-numeric count — no
  fail-open direction found); the `coverage` ledger's detail (§2 names it a decoration, and candor-rust's
  relaxation there was ratified); the callgraph/hierarchy SIDECAR readers (a sidecar is not a report);
  and `Loader`'s chained-dep reader, which already fails CLOSED on every shape this one failed open on.

- **A descriptive verb's INCOMPLETE hedge trailed off into an empty clause on both SCOPE causes.**
  `ReportCompleteness.incomplete()` has counted `outOfScope` since ⟨0.30⟩ and `unpeeked` since ⟨0.32⟩,
  but the sentence was still built from the three MANIFEST rows alone — so over a report whose only cause
  was one of them the line read, verbatim, `⚠ INCOMPLETE — the report(s) under this locator ,`. Measured
  on the previous build for the `outOfScope` cause (live since ⟨0.30⟩); latent for the unread cause only
  because the rule above could not reach that state. A hedge whose sentence says nothing is the
  deleted-disclosure defect inside the disclosure itself. Both causes now get a clause and a per-entry
  line, naming the function and the effect, or the exclusion class. Reports with no scope cause are
  byte-identical.

- **The ⟨0.32⟩ source peek leaked an empty `candor-peek*` scratch directory into the system temp dir on
  every FAILED compile.** `compileForPeek` creates the directory, and the caller deletes what it is
  *handed* — so the three exits that `return null` (javac errored, javac emitted no class, anything
  threw) each left one behind. The failure path is the common one here: a source excluded from a scan
  usually does not compile standalone, so the leak scaled with the arm's normal operation rather than
  with its errors. Measured on a real repo root — 2 exclusion classes, neither compilable without the
  project's own dependencies, **2 leaked directories per run, 201 accumulated** on the machine it was
  found on. Creating the directory and owning its cleanup are now one act, held in the method that
  creates it, for the same reason arming holds its sidecar removal: a second exit added later is a second
  chance to forget. The peek's ANSWER is unchanged — a policy-bearing scan of the same repo root produces
  a byte-identical report apart from the build id, which is exactly why counting was the only way to see
  this. Pinned by a `test/smoke.sh` row that counts `candor-peek*` before and after a scan (verified to
  leak 1 against the previous build, 0 against this one).

- ⚠ **A class that did nothing but READ HTTP HEADERS passed `deny Net` at exit 0 with an EMPTY function
  list.** The `URLConnection`/`HttpURLConnection` arm enumerated the verbs that LOOK like transmission —
  `connect`, `getInputStream`, `getOutputStream`, `getContent`, `getResponseCode`,
  `getResponseMessage` — and stopped there. Measured at `dec665f`:

  ```java
  public String type(URLConnection c) { return c.getContentType(); }
  public long   size(URLConnection c) { return c.getContentLengthLong(); }
  public String etag(URLConnection c) { return c.getHeaderField("ETag"); }
  public long   mod(HttpURLConnection c) { return c.getLastModified(); }
  ```

  Scanned under `deny Net`: **exit 0, `no violations`, `functions: []`.** `Content-Length` polling,
  `Last-Modified` cache validation and `ETag` checks — the ordinary reasons to touch a URL *without*
  reading its body — were the shapes this engine was blindest to.

  The JDK says so in its own source, so this is a fact and not a judgement:
  `sun/net/www/URLConnection.getHeaderField` opens with `try { getInputStream(); }`, and
  `sun/net/www/protocol/http/HttpURLConnection` does the same in its `getHeaderField(String)`,
  `getHeaderField(int)`, `getHeaderFieldKey` and `getHeaderFields` overrides. Every other member is
  *defined* as a call to one of them in `java.net.URLConnection`: `getContentType()` **is**
  `getHeaderField("content-type")`, `getContentLengthLong()` **is**
  `getHeaderFieldLong("content-length", -1)`, `getLastModified()`/`getDate()`/`getExpiration()` are
  `getHeaderFieldDate(…)`. Reading a header is a round trip; it just does not look like one at the call
  site.

  The existing owner arm is **extended in place**, never duplicated — the same three owners
  (`java.net.URLConnection`, `java.net.HttpURLConnection`, `javax.net.ssl.HttpsURLConnection`) answer one
  question, and a parallel arm is how two lists drift. The REQUEST side stays absent and stays pure:
  `getURL`, `getRequestMethod`, `get`/`setRequestProperty`, the timeout, cache and streaming-mode setters
  each return or assign a field in the JDK source, and a whole-owner rule here would fabricate Net on
  every builder-style HTTP wrapper in the corpus. Owners are matched fully qualified, so a project class
  that merely shares the simple name is untouched.

  **Corpus A/B, 933 jars** (the Gradle module cache + an exploded production war) under `deny Net`,
  `deny Exec` and `deny Fs`: **+67 functions reach Net, 0 functions lose any effect, and the Exec and Fs
  totals are unchanged** (34,392 and 208,950 either side). 9 artifacts moved, every gain hand-traced to a
  real header-getter call site in the bytecode — `commons-io`'s `CloseableURLConnection` delegating 14
  getters to a wrapped connection (and again through `jdependency`'s shaded copy), `spring-web`'s
  `SimpleClientHttpResponse.getHeaders` walking `getHeaderFieldKey(i)`/`getHeaderField(i)` (with 8 more
  arriving through `ClientHttpResponse.getHeaders`), `jsoup`'s `HttpConnection$Response.createHeaderMap`,
  `ant`'s `URLResource` last-modified/size lambdas, and `log4j-core`'s `HttpInputStreamUtil`. No
  artifact-level verdict flipped, because every one of those nine already reached Net elsewhere — the
  defect bites the project whose ONLY Net is a header read, which is exactly the fixture above. the field case's
  repo root and `build/classes/java/main`: unchanged on every policy. Pinned by
  `UrlConnectionHeaderReadTest` and two `HelpersTest` tables (whose over-charge controls — the
  request-side surface and a project class named `URLConnection` — passed before AND after), plus nine
  `test/smoke.sh` rows.

- ⚠ **`--parallel` swallowed the refusal the single route produces, and `gate --report` went GREEN over
  what it wrote.** A target that EXISTS but holds no `.class` — a resources-only jar, a sources jar, a
  merged-away shim, an unbuilt module — is unevaluable, and the single-target route says exactly that:
  the bytecode-not-source remedy on stderr, the verdict sink refused, exit 2, no report. Measured at
  `dec665f`, one argument over:

  ```
  jar cf empty.jar readme.txt                                  # a jar with NO classes
  candor empty.jar --policy P --json out.json     -> exit 2, the report sink left fail-closed
  candor --parallel out/ empty.jar                -> exit 0, out/empty.json written ORDINARY:
                                                     analyzed.count 0, functions [], no refusal marker
  candor gate --report out/empty --policy P       -> exit 0
  ```

  The gate did print a note ("1 of the 1 report(s) gated declare `analyzed.count: 0`"), but **a note
  beside exit 0 is not a verdict** — CI reads the exit code. It also broke ⟨0.32⟩'s own rule that a
  refusal must produce no report readable as a scan (SPEC §3.1 binds "any report a scan produced"): the
  parallel arm produced one whose naive read is PASS.

  A NONEXISTENT path was already collected as a failure, which is precisely why this stayed invisible —
  bad targets *looked* handled. The one unevaluable kind decided INSIDE `runScan` had no way back out to
  the arm that collects failures, so it was the only one that leaked a green report.

  The fix propagates the single route's refusal rather than inventing a third behaviour: the document is
  **written, not withheld** (a consumer that reads a missing file as "nothing to report" fails open by
  the other route, and a previous run's clean report left in place fails open louder) in the ⟨0.21⟩
  Row-1 shape arming already uses — `functions: []` + `analyzed.count: 0` + `unanalyzed` naming the
  target — so `gate --report` over it is INCOMPLETE (exit 2) with no new reader logic. Its §2.2 sidecars
  go with it (⟨0.28⟩: `callers`/`whatif` are answered FROM the call graph, and a confident blast radius
  over a scan that read no bytecode is the cardinal sin one file over). The refusal is PER TARGET and
  travels through the arm's existing failure channel, so a mixed run keeps every healthy target's
  findings and exits non-zero. Both routes and both sinks now read ONE sentence (`noClassFilesReason`) —
  the defect was two routes disagreeing about one target, and a copied reason string is one that drifts.
  The single route's report sink gains the accurate sentence too: it was already fail-closed, but its
  prose still said the run "crashed or was killed", ⟨0.31⟩'s false description of a deliberate refusal.

  **Corpus A/B, 933 jars** (the Gradle module cache + an exploded production war), `--parallel` before and
  after: **923 reports byte-identical; exactly 10 changed**, every one holding no analyzable bytecode —
  `listenablefuture-9999.0-empty-to-avoid-conflict-with-guava` (×2), `kotlin-stdlib-common` (×2, metadata
  only), `aws-java-sdk` / `aws-java-sdk-models` (aggregator / JSON only), and `kotlin-stdlib-jdk7`/`jdk8`
  (×4, whose only `.class` is a `META-INF/versions/9/module-info.class` the loader excludes). All 10 move
  **gate 0 → 2 under `deny Exec`, `deny Net` and `deny Fs`; a 24-artifact control sample and the field case's repo
  root and `build/classes/java/main` are unchanged on every policy.** Pinned by `ParallelRefusalTest`
  (whose over-charge controls — targets that DO have classes, and the mixed run's healthy sibling — passed
  before AND after) and by eight `test/smoke.sh` rows.

- ⚠ **`deny Exec` did not see a subprocess being ASSEMBLED — only one being launched.** This engine
  enumerated the launch verbs (`ProcessBuilder.start`/`startPipeline`, `Runtime.exec`, the `Desktop`
  openers) and the live-child control surface. Everything else on `java.lang.ProcessBuilder` read pure.
  Measured:

  ```java
  public ProcessBuilder arm(String[] argv) { return new ProcessBuilder(argv); }
  public void configure(ProcessBuilder pb) { pb.directory(new java.io.File("/")); }
  ```

  Scanned under `deny Exec`: **exit 0, `no violations`, `arm` reporting `inferred: []`** — a method that
  assembles a fully-armed invocation out of caller-supplied argv and hands it back, certified clean.
  Splitting build from launch across two methods (or two jars) left nobody holding the effect.

  An invocation object carries its own payload — program, argv, environment — and travels fully armed,
  which is why `cmds` extraction already anchored at `<init>` here: the type was recognised for the
  LITERAL and not for the EFFECT. SPEC §1 ⟨0.32⟩ now states the rule, and candor-rust (whole-type
  `std::process::Command`), candor-swift (`Process()`) and candor-ts (whole `child_process` module) were
  already charging the capability — java was the lone outlier.

  The fix is the shape the spec requires: **the whole type is `Exec`, with the proven-pure surface carved
  out as a named DENYLIST** — never the inverse, since a wrong carve-out over-charges loudly while a
  forgotten allowlist entry under-reports silently. Carved out: `environment()` (still `Env` — the child's
  env map, not an added capability), the NO-ARG read-back overloads (`command()`, `directory()`,
  `redirect{Input,Output,Error}()`, `redirectErrorStream()` — keyed on the DESCRIPTOR, because each shares
  its name with the setter and a blanket "takes no argument ⇒ pure" would exempt `start()` and
  `inheritIO()`), and the §4 Object protocol.

  **Measured for over-charge, which is the half that decides it.** JVM corpus A/B, 933 jars (the Gradle
  module cache + an exploded production war) scanned under `deny Exec` before and after: **0 artifact-level
  verdict flips, 0 functions losing an effect, 0 functions newly flagged.** A bytecode census explains that
  null result rather than leaving it to luck — the corpus holds 21 `ProcessBuilder` member call sites in 9
  methods, and every one of those 9 launches in the same body. the field case's `build/classes/java/main`:
  byte-identical reports, unchanged verdict. Pinned by `ExecInvocationCapabilityTest` (whose four
  over-charge controls passed before AND after) and four-way by conformance PART 66.

- ⚠ **`gate --report` over a report SET joined by bare `fn`, so adding an unrelated sibling turned a
  refusal into `policy ✓`.** SPEC §2.2 requires a consumer to join by `hash` — "names may legitimately
  repeat across packages" — and this engine keyed every accumulator on `fn`. Measured: gating one member
  refused a scoped rule at exit 2, and gating that SAME member beside a sibling exited 0. A false green
  produced by ADDING a report, which is a cardinal sin.

  The harm was not two functions' effects merging. The member carried an `Unknown` with no reachable
  reason — UNANSWERABLE, so the gate refused; the sibling gave that NAME a reason, the filter saw a class
  set the rule does not deny, and tolerated. **Union is safe for EFFECTS and unsafe for REASONS**: adding
  an effect can only add violations, adding a reason turns "I cannot say" into "I checked, it's fine".

  Nodes AND edges: `calls` names callees by bare `fn`, so hash-keying the node table alone would leave the
  graph joining by name one layer down. A callee resolves against a UNIQUE declarer; a name TWO units
  declare gets **no edge** (picking would invent a reach) but **contributes `Unknown[dispatch]`** at the
  caller — dropping it silently reopened the same defect by another route, measured as a red verdict going
  green by adding a report. Names now travel beside the keys, so policy scopes still match, the zero-match
  disclosure still binds, `unverified --class` / `fix` / `fix-gate` still resolve, and every violation row
  still carries the function NAME (§3.3.1 byte-equality with `scan --policy`).

  Ordinary verdicts are unchanged: 5 real jars × 6 policies × 6 verbs — including 1514-row and 489-row
  verdicts, 6875 `--class dispatch` selections and 913 `fix-gate` remedies — are byte-identical on both
  routes, and the two routes still agree row-for-row wherever they did before.

- **The `--gate-json` FILE sink gets the shutdown hook the stream sink has had since ⟨0.28⟩.** This class
  has **37 raw `System.exit(2)` calls** against 3 that write a refusal document, so on 37 paths the file
  sink kept the arming stub — a guess made *before* the run started, saying the run "failed, crashed or
  was killed". ⟨0.24⟩ pins that field as a string naming the cause, and a wrong one sends the operator
  after a failure that never happened.

  Enumerating the 37 was considered and rejected, for the reason `armGateJsonStream` already gives:
  *"a shutdown hook rather than a write at each exit site … the rule is over the RUN, not over the sites
  anyone enumerated."* The next site added would escape the enumeration. The hook knows the one thing the
  stub cannot — that the run is over — so a raw exit now reports "this run EXITED before a verdict could
  be decided", a decided refusal keeps its own specific cause, and a real verdict is left untouched. That
  last one is the control: every other assertion is satisfied by a hook that rewrites everything.

- **The docs drift gate could not see the JSON spelling of the spec version, and the ⟨0.32⟩ sweep proved
  it.** smoke.sh's family-identity block asserts `README contains "spec $BSPEC"` — a POSITIVE existence
  check, satisfied by one correct prose mention and structurally blind to a second, STALE claim in the
  same file. So the bump rewrote the prose everywhere and left README's `--gate-json` example printing
  `# → { "spec": "0.31", … }`, three lines under a correct `spec 0.32`. That is the literal shape a
  reader copies into a CI assertion, and it survived the bump, the doc sweep and CI.

  The gate is now UNIVERSAL as well as positive: every `spec <X.Y>` claim in README.md and AGENTS.md —
  prose, hyphenated, or `"spec": "X.Y"` — must equal the spec the BINARY declares, still derived from
  `--version` and never written here as a literal. Historical markers keep the family's
  `(spec X.Y, informative)` exemption rather than a list of tolerated old versions, and a CONTROL runs
  before the sweep: a broken exemption prints nothing, which is exactly what a clean run prints, so the
  instrument is calibrated before its silence is read as evidence. candor-swift's `AgentsDocDriftTests`
  already carried this shape and was clean on the identical line for that reason — this is that check
  ported, not a third convention.

- The jbang catalog's DESCRIPTION names candor-spec 0.32. The `script-ref` beside it still points at the
  v0.31.0 jar and moves only after the 0.32.0 release asset exists — the standing split: a description is
  a CONTRACT CLAIM and moves with the floor, a `script-ref` is a RELEASE PIN and moves after publish.

## [0.31.0] — 2026-08-20

- The jbang catalog's `script-ref` moves to the v0.31.0 jar, now that the release asset exists and
  resolves (200). It is a pin to a published artifact, so it moves after the publish, never with it.

- **A refusal's `--gate-json` document described a crash.** This engine's stderr on an unevaluable target
  is the family's model (it names the build command), but the machine document still held the arming stub
  — "the run failed, crashed or was killed" — for a run that deliberately refused. ⟨0.24⟩ pins that field
  as a string naming the cause, and whoever reads the document is exactly whoever cannot go and look at
  stderr. Both refusal sites (no such path, and a path holding no `.class`) now replace the stub with the
  real cause and carry the remedy in it.

- The jbang catalog's DESCRIPTION said `candor-spec 0.30`. It is a contract claim and moves with the
  floor; the `script-ref` URL beside it is a release pin and moves after publish, when the asset exists.

- **`CANDOR_TIMING=1` — opt-in phase timings on stderr.** Added to answer one question with a
  measurement instead of an intuition: the agent edit-time loop re-analyses everything when one class
  changed, and the proposed fix is a per-class cache, which is only worth building if the time is
  actually spent per class. Over three independent targets the closure is **1.3–3.4%**, while
  `analyze+edges` is 72% on a 2,602-class tree and 2–4× the parse everywhere — parse plus analyze is
  ~90% of the run, and that is exactly what a per-class cache skips.

  Off by default and stderr-only, because this engine promises byte-equality between the scan route and
  the gate route: a diagnostic that could reach a report or a verdict is a defect, not a diagnostic. It
  is pinned in both directions, with a third assertion requiring the timings to actually appear — the
  two obvious rows are each satisfied by a timer that does nothing.

- **Pinned: the multi-release peek does not put a partner host in `netPartners`.** The equivalent defect
  was measured in candor-rust the day the key landed. This engine is safe for a structural reason rather
  than a guard — its peek runs on its own thread and so owns its own `ThreadLocal` context — and that is
  the kind of reason that stops being true quietly, so it is pinned behaviourally now, with the
  over-charge control (the partner reached from the JUDGED class) in the same test.

- **⟨0.31⟩ `netPartners` — the ambient config that moved a verdict is named in it.** Under
  `deny Net[unknown-host]`, a call to `partner.example` exits 1; adding `net-partner partner.example` to
  an ambient `.candor/config` exits 0, and nothing named the file, its path, or the host. The report
  envelope now carries `netPartners: { config, hosts }` — which config declared partners and which of them
  **participated** — and both `scan --policy` and `gate --report` put the list of those records in the
  verdict. Verified byte-equal. Additive: no declaration, or one that never matched, carries the key
  nowhere.

  The path is recorded where the partners are LOADED, from the same `Config` object, exactly as
  `vocabularySource` is for `unknown-alias` — so the disclosure cannot name a different file from the one
  that supplied the vocabulary. `gate --report` **copies** the producer's record rather than recomputing
  it: that route has no target to anchor `net-partner` at.

- **`ReportWriter` had its own copy of the `netClass` computation — deleted.** It was a hand duplicate of
  `Policy.netClassesOf`, identical logic maintained twice. Found because the ⟨0.31⟩ accumulation went into
  Policy's copy and the report came back carrying `known-partner` with **no** provenance: the class a
  reader sees was decided by the other copy. `ReportWriter` now calls the one implementation. Two
  implementations of one decision is the defect this rung exists to disclose, and it was in this engine.

## [0.30.0] — 2026-08-19

- **jbang catalog → v0.30.0.** `jbang candor@tombaldwin/candor-java` now resolves the 0.30.0 fat jar.
  The pin moves after the release exists, never before it — until this commit the catalog pointed at the
  0.29.1 jar while its own description named spec 0.30.

- **Spec floor 0.30.** The declaration this build emits as `candor.spec` moves with the family; see
  candor-spec's changelog for the rung.

### ⚠ ⟨0.30⟩ VERDICT-AFFECTING — a gate that was GREEN can now exit 2

**What changed.** When a policy is configured, candor "peeks": it reads the files the scan itself
excluded (test files, build scripts, archives under the root, files outside the build's program) and
reports any that perform an effect the policy DENIES. Until now that block was disclosure only — ⟨0.29⟩
required the exit code to stay exactly what it would have been without it. **It no longer does.** A
non-empty `outOfScope` now makes the verdict `ok: false`, `incomplete: true`, **exit 2**.

**Why.** The ⟨0.29⟩ rule assumed the peek surfaces UNCERTAINTY, which a gate may reasonably decline to
act on. Measured on published 0.29.1, it does not: it resolves a CONCRETE denied effect and names the
function. Under `deny Net`, `axios` had **37 functions the engine had concluded perform Net** — printed,
per function — and still exited 0 with `policy ✓`. (`axios` ships 5 real `.ts` files, every one a type
test, against 160 `.js` implementation files.) Also measured: `node-fetch` 15, `ky` 9, `execa` 9, `zx` 3,
`ofetch` 1. An engine that concludes a function performs the denied effect, prints that conclusion, and
then certifies the tree is committing the cardinal sin holding its own evidence.

**Exit 2, not exit 1.** These functions are never reported as `violations` and never appear in
`functions`: the gate did not JUDGE them, so claiming a violation would be false in the other direction.
Exit 2 says *I could not see enough of this tree to answer*, reusing the `{ok:false, incomplete:true}`
vocabulary ⟨0.21⟩ already defines. A real violation (exit 1) still dominates.

**What does NOT change.** The block is bounded to effects your policy DENIES, so the trigger is never
"you excluded something" but "you excluded something that does the thing you forbade". Across 27 real
packages this flips 6 and leaves 14 green — every one of those with an empty peek, because the scan read
them in full. **Measured more broadly since:** across 37 real projects and 4 realistic policies
(`deny Net`/`Exec`/`Fs`, `pure`), **16 flip at least one gate**; of 96 gates green under 0.29.1, **31 now
exit 2**. Verified by reading the named code, **29 of those 31 are genuine** — serde's `build.rs` running
`rustc`, clap's completion tests spawning shells, alamofire launching `/usr/bin/leaks`, axios's 160 unread
`.js` files. **Jar and class-directory targets are unaffected**: java flipped 0 of 14, because there is
nothing under such a root to peek. A present-and-empty `outOfScope` stays exit 0. A report produced with NO policy has no
`outOfScope` key at all, and gating it stays exit 0, so pre-⟨0.30⟩ reports are unaffected on contact.

**If this turns your gate red.** Read the `⚠` lines: each names a function, its file, and the effect.
The verdict document carries the same list under `outOfScope` for machine consumers. Then one of:

- **Bring the files into the scan** so the gate judges them properly — `--include-tests` (rust) or
  `--allow-js` (ts). Expect the truth rather than a pass: axios under `--allow-js` exits 1 with 27
  genuine violations. **There is no flag for every class**: nothing brings a rust `build.rs`, a swift
  harness target, or a **ts test file** into scope — candor-ts filters test paths unconditionally and
  has no `--include-tests` — so those need one of the options below.
- **Scope the rule** so it does not reach the excluded code (`deny Exec src`) — measured working on rust
  and swift for exactly the build-script and test-target cases above.
- **Address the effect**, which is the point of the gate.

**There is no opt-out.** No flag, environment variable or config key restores the ⟨0.29⟩ behaviour. The
rung is a decision about what a green gate means, and a halfway setting would be a second meaning. If you
are not ready, the escape is the engine pin — do not upgrade yet.

**A known over-charge, stated rather than discovered.** A write to a stream or file descriptor reached
through a helper can be charged `Net`, because `tty.WriteStream` extends `net.Socket`. It accounts for 2
of the 31 measured flips (execa under `deny Net`). It predates this rung — ⟨0.30⟩ only makes it
verdict-bearing — and it is a classifier fix with its own risk, so it is being made separately rather
than folded into a release.

**The finding states what candor CONCLUDED, not what is true.** The reason string reads *"candor's
analysis reaches this effect"*, not *"the effect is real"*. For 29 of the 31 measured flips the stronger
wording would have been accurate; for the 2 above it would not, and this family rates a FALSE disclosure
worse than a missing one. A finding that asserts ground truth makes a claim the analysis cannot support.
No verdict changes, and the `did NOT judge` phrase PART 48 pins is untouched.

### Added — the peek now reads multi-release overrides

A multi-release jar ships version-specific classes under `META-INF/versions/<N>/`. candor analysed the
BASE class and skipped the override, so **an effect present only in the versioned copy — the copy a JVM
of that version actually runs — sat outside every verdict.** Measured on `log4j-api:2.23.1`: scanning the
base copies against base-with-overrides-applied gave **21 functions a materially different verdict** and
left **5 that exist only in the versioned copy** unjudged. The peek now reads them through the same
parse and classifier, and under ⟨0.30⟩ a denied effect found there moves the verdict. A jar whose
override is clean stays green.

### Fixed — a dependency's disclosed uncertainty reaches its callers

A chained dependency entry whose ONLY signal was `incomplete` (no effects) was dropped before its marker
could propagate, so a caller read certainly-nothing about a callee that had declared it could not be
fully seen. This engine's own report writer began emitting that shape at 0.29.1, so our own reports held
entries the chaining path could not carry.

### Fixed — found by an adversarial review of the rung above, before release

- **A corrupt `outOfScope` key failed OPEN.** A present-but-malformed key was coerced to nothing, so
  `gate --report` answered exit 0 / `ok: true` over a report whose peek had resolved a denied effect —
  the exact fail-open coercion the strict read exists to prevent. It now refuses (exit 2), naming the key.
- **The peek used the GATE'S OWN matcher.** It had flattened the policy into a set of effect NAMES,
  which discards `Net[known-partner]`-style destination classes and rule scopes, and reads `pure` — a
  deny rule with an empty effect list meaning *every effect except Unknown* — as denying NOTHING. So the
  strictest policy silently disarmed the rung (exit 0 where `deny Exec` exits 2 on the same tree), while
  a class-filtered rule fired on hosts it does not deny. Both directions are gone.
- **`unverified --strict` and `fix-gate --strict` follow the gate.** They answered clean at exit 0 over a
  report `gate --report` refuses at 2, which breaks the standing rule that an advisory verb must never be
  less sensitive to incompleteness than the gate over the same bytes.
- **The finding text no longer contradicts the verdict** — it said "the verdict does not account for it"
  directly above the line saying the verdict is incomplete because of it.

- **An unreadable multi-release override claimed to have been read.** The "did anything fail to parse"
  check ran after the "is there anything here" check, so a jar whose versioned copies ALL fail to parse
  was indistinguishable from one with none — and the class then published `peeked: true` beside an empty
  `outOfScope`, which is the sentence *I read every override and none performs a denied effect* over an
  override nobody read. Measured with a versioned copy at bytecode major 99 performing `Exec`: exit 0.


## [0.29.1] — 2026-08-18

- **`jbang-catalog.json` names v0.29.1**, after the URL was RESOLVED (HTTP 200, 1142085 bytes,
  byte-matching the release asset). A pin naming a URL is not the URL existing.

- **An UNCOVERED package whose key could not be formed was dropped instead of disclosed.** The κ ledger
  keys on the package name, derived as `owner.substring(0, lastIndexOf('/'))` — so a class in the
  DEFAULT package has no slash, yielded `""`, and the `!pkg.isEmpty()` guard skipped BOTH the
  `coverage.uncovered` ledger and `blindDirect`. A floored call into an external default-package class
  was therefore invisible twice over: no uncovered entry, and no blind marker propagated to its callers.
  Every package-QUALIFIED owner discloses at a single call; only the one whose key could not be formed
  vanished. Now disclosed under the stand-in `(default package)` — chosen after `<default>` reached the
  report as `"\u003cdefault\u003e"`, the serializer HTML-escaping it; a real Java package can contain
  neither parentheses nor a space, so the stand-in cannot collide with one. OVER-CHARGE CONTROL: on
  hadoop-common and kafka-clients the uncovered count (72, 18) and the effectful-function count (15439,
  30912) are unchanged, and no `(default package)` entry appears.

- **`test/smoke.sh`'s boundary row is STRENGTHENED rather than deleted.** It asserted the consumer is
  ABSENT from the report without `CANDOR_DEPS` — which pinned the silent half of exactly this defect.
  It now asserts the two things that matter separately: no `Fs` is INHERITED across the boundary, and
  the boundary is DISCLOSED (`invisible` names the unseen package). Found while fixing the above.

- **…and that fix is now PINNED.** A pre-release reviewer confirmed by reverting that it shipped with no
  regression coverage at all: the arm could be deleted and candor-java's entire suite stayed green, its
  only evidence being a corpus measurement no CI workflow runs. `IncompleteOnlyReachesTheReportTest`
  closes that, and is calibrated — it FAILS with the arm removed. The fixture injects into
  `surfaceIncomplete` rather than provoking the marker, because every natural producer attaches an EFFECT
  alongside it (a runtime-SQL call yields `Db` AND `incomplete:[Db]`), and a method carrying both is
  admitted by the filter's FIRST arm — so it cannot tell a fixed writer from a broken one. The reasoning
  is in the test's header, including why the dependency route cannot supply the shape either.

- **⚠ CARDINAL-SIN CLASS — uncertainty was computed and then DISCARDED at the report boundary.** The
  serialization filter admitted a method for four reasons (it has effects, is an entry point, is blind,
  or its class declares a capability) and `incomplete` was not one of them. Absence from `functions`
  MEANS PURE, so a method whose only signal was "candor could not fully see this" was serialized as
  certainly-nothing. The `incompleteAcc` fixpoint had already computed it correctly — this was a loss on
  the way out, not a propagation failure. MEASURED on sqlite-jdbc 3.46.0.0 in a corpus round:
  `org.sqlite.JDBC.getPropertyInfo` and `JDBC3ResultSet.getColumnCount` both read PURE while calling
  callees disclosed `incomplete: [Db]`; `check_honesty.py` said DISHONEST and says `honest ✓` with the
  fix. Both callees were in the report only by luck (their class declares a capability, so the fourth arm
  caught them) — their callers had no such luck. **This is the shape that was a cardinal sin in
  candor-swift on Alamofire (2026-08-13), reached here through serialization rather than propagation.**
  OVER-CHARGE CONTROL: +0 functions on gson, commons-lang3, jackson-core and joda-time — it admits the
  uncertain, not the merely uninteresting. Gated by pinning sqlite-jdbc into the standing corpus, where
  TWO independent oracles catch it: the honesty invariant, and oracle [2] (1708/1710 propagated against
  the published jar, 1713/1713 with the fix).

## [0.29.0] — 2026-08-17

- **`jbang-catalog.json` names v0.29.0.** Its DESCRIPTION carries the current contract
  (candor-spec 0.29), and its `script-ref` moved only once the release existed — the URL was
  RESOLVED first (HTTP 200, 1141969 bytes, matching the release asset), because a pin naming a URL
  is not the URL existing, which is the 404 `release-preflight [3]` exists to prevent.

- **⟨0.29⟩ REVIEW FIX — the `forbid`/`only` boundary disclosure was silent for an ALL-PURE dependency.**
  It was gated on `crossDeps` (entries JOINED), not on a report being READ — the exact distinction its own
  commit message had specified. A dependency whose reached functions are pure contributes no entry, and a
  class-directory report carries no `package` key either, so `depChainedPkgs` was empty too; only a count
  of reports READ answers the question. MEASURED four-way with an all-pure dep: rust and ts warned, java
  and swift did not.
- **⟨0.29⟩ `forbid`/`only` stop at the SCAN BOUNDARY, and now say so.** Both are matched over the call
  graph; a chained dependency contributes EFFECTS, not EDGES, so a function calling into a dep has an
  empty adjacency and the crossing is invisible to them. MEASURED with a dep chained:
  `only model -> util` answered `policy ✓` over a call into the dependency while a LOCAL unpermitted scope
  in the same run fired AS-EFF-011 — the rule was armed; the boundary was the gap. **Worse for `only`**,
  which asserts A reaches the listed scopes AND NOTHING ELSE — a completeness claim — and exists precisely
  because `forbid` fails open: a package that calls a third-party library is not a leaf, and the gate
  called it one. Disclosed on the advisory channel beside the verdict, the ⟨0.29⟩ `outOfScope` posture:
  say what was not judged, leave the exit code alone. Making the rules cross would need dep-report EDGES
  and would force operators to enumerate third-party scopes in an `only` list — the enumeration-that-rots
  that form was designed to escape. Silent when no dep is chained, and when the policy carries no name rule.
- **⟨0.29⟩ a malformed `net-partner` line was kept as a junk host instead of being disclosed.** The
  grammar is `net-partner <host>`; the `=` spelling an operator reaches for by habit
  (`net-partner = partner.example`) parsed as the HOST `"= partner.example"`, entered the partner set, and
  matched nothing for the rest of the run. **The direction is SAFE** — the gate stays armed, so nothing is
  certified that should not be — which is exactly why it sat unnoticed in ALL FOUR engines: the operator
  believes a partner is declared, the verdict disagrees, and no line connects the two. ⟨0.28⟩ gave POLICY
  files an `ignored` block for this shape; config files had no equivalent anywhere. Now warns and skips,
  which is the contract candor-java's own config doc already claimed for *"every other malformed line in
  this file"*. A well-formed line stays silent.
- **⟨0.29⟩ a JDBC PARAMETER BINDER's value was read as a query, fabricating a table.**
  `PreparedStatement.setString(1, v)` and its siblings take a VALUE, never SQL, but they sit on a
  SQL-bearing owner with a `String` in the descriptor — so the table-literal window read them, and a value
  that happens to parse as SQL became a table. MEASURED: `p.setString(1, "SELECT * FROM audit_log")` on a
  statement whose SQL is a RUNTIME value published `tables: ["audit_log"]`, a table that query may never
  touch. The verdict stayed safe (the `prepareStatement(runtimeSql)` call marks `incomplete` on its own),
  so this is a fabricated SURFACE rather than a certification — candor-ts had the same shape WITHOUT the
  hedge, and there it certified. Excluded by the `set…` prefix, which is JDBC's own closed naming boundary
  for the whole binder family rather than a curated list that rots.
- **⟨0.29⟩ `gate --report`'s `allow` refusal stated a premise this rung made false.** The message said the
  AS-EFF-008 surface-completeness marker *"does not ride the report wire"*. It rides now: `incomplete` is
  published per function and declared in `resolves`. MEASURED — reports carry
  `resolves: ["fs","incomplete"]` and `incomplete: ["Fs"]` on the masked unit, and the verb still refuses.
  **Refusing remains correct** (a producer that does not declare the marker cannot be gated on, and
  answering per-report would make one engine evaluate where its siblings refuse, splitting the verb), so
  only the stated reason changes and exit 2 is unchanged. SPEC §6.2 had already corrected this same
  wording for itself in ⟨0.24⟩ — *"This clause first said the marker 'does not ride the wire', flatly.
  That is FALSE…"* — while the engines kept shipping the flat version. A user-facing message describing a
  limitation the code has since removed is worse than a stale code comment: operators read this one.
- **⟨0.29⟩ ⚠ the XML `parse(File)` precision branch reintroduced the false PARTIAL `fs` claim PART 31
  caught.** That branch adds `Fs` outside `effectMetadata` — the single place a classified effect is
  refined — so `fs` came back ABSENT, and absent is not neutral here. `effectMetadata`'s own comment
  states the harm and names the fixture: *"Recording nothing let a caller of this function inherit a
  neighbour's ["write"] and thereby claim 'writes but never reads' … Found by conformance PART 31 on its
  first run: `mixed()`, calling one writer and one undetermined-kind callee, reported fs=["write"]."*
  MEASURED, same fixture, same wrong answer: `parseFile` `fs: None` + `generalWrite` `fs: ["write"]` →
  `mixed` `fs: ["write"]`. Now records `read` — not the `FS_UNKNOWN` poison — because the branch's own
  comment already proves the direction (*"reads this file for sure"*), which is strictly better than
  abstaining. `mixed` reports `["read","write"]`; the pure-writer control is unchanged.
- **⟨0.29⟩ ⚠ `excluded[].peeked` claimed a read the peek had not finished.** The rung already made
  the flag an OUTCOME rather than a lookup on the exclusion class, and stopped one level short. The peek
  reuses this engine's own entry point, so it produces its own ⟨0.21⟩ `unanalyzed` manifest — and
  the peek read only `functions` and discarded it. An archive that OPENED and whose classes ASM could not analyze therefore published
  `peeked: true` beside `outOfScope: []`, byte-identical to a clean peek, on ALL FOUR engines. The
  ⟨0.26⟩ partial-manifest rule failing inside the rung built to enforce it, in the same field, twice.
  The claim is withdrawn PER CLASS — a parse failure is a fact about one file — and an unread file that
  cannot be attributed to a class withdraws the claim for all of them. SPEC §2, conformance PART 52,
  calibrated in both directions: reverting the fix fails shape A, and publishing the SAFE value
  unconditionally fails the control that notices the feature has been deleted.
- **⟨0.29⟩ ⚠ `only` violations carry their OWN code, `AS-EFF-011`** — not `forbid`'s `AS-EFF-009`. A rule
  code is the handle a CI suppression, a dashboard link and an alert filter key on, and the two forms are
  opposite constructs: must-not-reach versus must-be-on-the-list, with opposite remedies. **The decisive
  argument is timing.** Before this rung an `AS-EFF-009` suppression meant exactly *"I have accepted a
  `forbid` crossing"*; shipping `only` under it would make every existing suppression silently begin
  muting a class of violation its author never accepted — a fail-open change to an operator's config, made
  by us and invisible to them, which is the argument `only` itself is built on turned on the tool. Free to
  fix before release, breaking after it. Pinned by PART 49, which asserts both halves: 011 present AND 009
  absent, since a row checking only the first would pass on an engine emitting both.
- **⚠ ⟨0.29⟩ Four review findings, three of them false all-clears.**
  - **`only`'s permitted scopes used the fail-OPEN matcher.** `scopeMatches` makes the last segment a
    PREFIX, which is fail-CLOSED for deny/forbid and the exact inverse for a PERMISSION: measured,
    `only app.M -> app.util` permitted `app.utilities_untrusted.U.exfil`. Permitted scopes now match by
    exact segment run (`scopeMatchesPermitted`); `from` keeps the prefix rule, since matching more there
    constrains more.
  - **`excluded[].peeked` was read out of a per-class table**, so a scan with no policy, or one whose
    every jar failed to open, published `peeked: true` beside an empty `outOfScope` — "I looked and found
    nothing" about files nobody opened. It is an OUTCOME now, and a jar that could not be opened is
    counted and disclosed rather than skipped by a bare `continue`.
  - **A jar INSIDE the scanned jar could never be peeked**, because `load()` closes the zip filesystem on
    the way out and every later read throws `ClosedFileSystemException` — swallowed, leaving
    `peeked: true` + `outOfScope: []` over a Spring Boot fat jar, the canonical JVM artifact. Its own
    class now, `peeked: false`, with a reason that says to scan it directly.
  - **The synthetic ⟨0.23⟩ union entry published other implementers' `paths`/`cmds`/`tables` while
    hard-coding `incomplete` to empty** — reintroducing, one hop over, the false all-clear the ⟨0.29⟩
    `incomplete` field was added to close. A union that widens the surface must widen the doubt that
    qualifies it; the merge path had the same hole from the other side.
- **⟨0.29⟩ `source-without-class` no longer fires on ordinary Kotlin/Scala/Groovy.** Filename == class
  name is a JAVA rule, not a JVM-language one, so the nudge fired on fully-compiled code — and a nudge
  that fires on healthy projects is one people learn to scroll past, which costs this arm the only
  disclosure it has.
- **⟨0.29⟩ The peek thread has a deadline, and an interrupted join no longer falls through.** It joined
  unbounded with `System.err` pointed at the null stream, so a pathological archive hung the scan SILENTLY;
  and an interrupt was caught and execution carried on to publish a list the peek thread was still
  appending to.
- **⟨0.29⟩ `resolves` now declares `incomplete`** (SPEC §2.1). An absent `incomplete` is overloaded
  between "this producer does not compute undetermined locators" and "it computed them and found none" —
  exactly the ambiguity `resolves` was built for, one field over from the `fs` case that motivated it. A
  producer that computes the surface declares it; one that does not MUST NOT, since listing it would turn
  "unimplemented" into a false "nothing undetermined". Pinned by conformance PART 50, which checks the
  declaration BEFORE reading any absence as meaningful.
- **⚠ ⟨0.29⟩ SPEC §2 `incomplete` — the effects whose LOCATOR a unit could not determine, now PUBLISHED
  and CHAINED.** This engine computed the fact (`surfaceIncomplete`, transitive through the same
  `literalFixpoint` the literal surfaces use) and kept it internal, so a consumer chaining its reports had
  nothing to carry. MEASURED, and it is a false all-clear rather than a wire nicety: a dependency whose
  `Fs` path is a runtime value published nothing to say so, and a consumer that ALSO wrote ONE allowed
  literal joined `paths: ["/tmp/lit"]` with no marker — `allow Fs /tmp/lit` answered **`no violations`**
  where candor-rust charges AS-EFF-008 on identical code. An absent `paths` is overloaded between "reaches
  no path" and "reaches a path I could not see"; this field is the only thing separating them. `Net` was
  already covered — ⟨0.20⟩ gave it a wire form (`netClass ∋ unknown-host`) — and `Fs`/`Exec`/`Db` had
  none. Emitted on the entry, read on a chained dep (`DepFn#incomplete`), applied at `inheritDepFn`, and
  pinned four-way by conformance PART 50. A synthetic ⟨0.23⟩ union entry carries none of its own, and a
  merge preserves the real entry's.
- **⟨0.29⟩ `only <A> -> <B> [<C> …]` — the PERMISSION form (SPEC §6.2, AS-EFF-009).** A method in scope
  `A` may reach `A` itself and the listed scopes, and nothing else. **`forbid` FAILS OPEN — a dependency
  you forgot to prohibit is silently permitted — so "this package is a leaf" could only be spelled as an
  enumeration of what it must not reach, a list that does not cover a package added tomorrow and says
  nothing about it.** `only` fails SAFE. Found by pointing this engine's own architecture gate at candor,
  where the natural `forbid io.poly.candor.model -> io.poly.candor` self-fires at 58 violations.
  The walk STOPS at a permitted scope (a permitted callee's own dependencies answer to the rules about
  IT); `A -> A` is implicit; zero-match is measured on `from`, since that is the scope the rule makes a
  promise about; the rule kind counts toward the ⟨0.28⟩ zero-rule check, so an `only`-only policy is armed
  rather than refused; and `parsepolicy` carries an `only` block, because a kind missing from the witness
  is a kind a consumer's diff cannot see.
- **⟨0.29⟩ …and a report route REFUSES it (exit 2), rather than evaluating it.** Stricter than `forbid`'s
  case: `forbid` asks whether ONE named crossing is present, `only` asks whether EVERYTHING reached is on
  a list, so a report that omits a crossing turns a green into a claim of COMPLETENESS. **Caught during
  the port**: the gate discloses the unanswerable kinds and then REMOVES them from the evaluation, and the
  new kind was disclosed without being removed — so the gate would have walked it anyway. The symptom was
  a stray zero-match line the `forbid` path does not print; the defect was the evaluation, one `clear()`
  away.
- **⟨0.29⟩ ⚠ The report declares what the scan chose not to open, and READS what it can.**
  `analyzed.count` is a NUMERATOR; the file selection that produced it appeared nowhere, so a consumer
  could not tell whether the answer was to the question they asked. Measured on this engine 2026-08-15:
  pointed at a REPO ROOT under `deny Exec` — exit 0, `no violations`, `analyzed {count: 3}` — over a tree
  holding `src/com/x/Deploy.java` calling `Runtime.exec("curl … | sh")`, present and never compiled, so
  no class existed and nothing said so. Two halves, per candor-spec/FILE-SET-DESIGN.md §5.2:
  - `excluded` — one entry per class, with a count, a `peeked` flag and the engine's own reason. ALWAYS
    emitted, `[]` included: ⟨0.27⟩ makes a zero-match a positive statement, and ⟨0.26⟩ makes an absent
    key mean "this producer cannot answer". Counts, never file lists.
  - `outOfScope` — THE PEEK. An effect the policy DENIES, found in a file the gate did not judge,
    reported as its own kind. The verdict does not move: exit unchanged, `violations` untouched, the
    function absent from `functions`. Policy-SCOPED (no policy ⇒ the key is absent, because nothing was
    asked) and BOUNDED by the policy (`deny Net` says nothing about an `Exec` in a jar).

  **THIS ENGINE'S EXCLUSION IS A DIFFERENT KIND, and the rung is shaped by it.** The other three arms
  make a SCOPE decision among files they can read — a build script, a tsconfig program, a SwiftPM target
  — and their peek reads what they skipped. candor-java reads BYTECODE. So:
  - `source-without-class` (`peeked: false`) is not a scope decision at all; it is closer to an operator
    error, and it gets a NUDGE — how many JVM sources have no compiled class, how many classes there
    were, and what to scan instead — because "1 class from 300 sources" is a fact about how much of the
    project the verdict is *not* about.
  - `archive-under-the-scan-root` (`peeked: true`) is what the peek actually reads: a `.jar`/`.zip` under
    the scan root is bytecode this engine reads perfectly well and that a `.class`-filtering walk never
    opens. `build/libs/app.jar` beside `build/classes` is the ordinary shape.
  - `build-output-archive` (`peeked: false`) — a jar under `build/` · `target/` · `out/` · `.gradle/` ·
    `node_modules/` is DERIVED output; its contents come from the sources the gate already judges.
    MEASURED on this engine's own repo: peeking them charged one gson class six times, once per fat jar
    in `build/libs`, beside the single real finding — the checked-in `gradle/wrapper/gradle-wrapper.jar`,
    which fetches over the network on every `./gradlew` and which no gate here had ever mentioned. The
    test is on the path RELATIVE to the scan root, so pointing the scan into the build tree makes them
    ordinary archives again; otherwise it would be a rule that silently exempts whatever the operator
    most wanted looked at.
  - `multi-release-override` (`peeked: false`) — the base class of each is analyzed, the versioned copy
    is not, so an effect present only in the override is outside the verdict.

  A recursive `runScan` over the archive — `load()` already reads a jar, so the peek is this engine's own
  entry point over a different file rather than a second pass, and "same classifier, different file set"
  is true by construction rather than by review. It runs ON A THREAD because `runScan` calls
  `resetState()` and the analysis context is thread-local: peeking on the calling thread would destroy
  the analysis whose report it is about to join. A qual the gate ALREADY judged is never reported as
  out-of-scope — "the gate did not judge this" is a claim, and a repo root holding both `build/classes`
  and `build/libs/app.jar` holds the same code twice. A policy this engine REFUSES leaves the key ABSENT
  rather than `[]`: §3.1's answerability binds every producer that reads the policy, not the gate alone.
- **⟨0.29⟩ `peeked` on every `excluded` entry, family-wide.** An empty `outOfScope` says "I read the
  excluded files and none held a denied effect", and it may claim that only about the classes it actually
  read. candor-rust and candor-ts answer `true` throughout (their peek is an exact complement of their
  scan); this engine and candor-swift do not, and without the flag their `[]` would certify files nobody
  opened — the ⟨0.26⟩ partial-manifest failure, where a partial answer is worse than an absent one.
- **⚠ stdout could truncate in TOTAL SILENCE, and `--agents` was the sharp case.** `PrintStream` swallows
  `IOException` — documented behaviour — and there were **zero `checkError` calls in `src/main`**.
  MEASURED inside Linux against a 4096-byte pipe (`F_SETPIPE_SZ`) whose reader closes mid-write:
  candor-java exited 0 with an **empty stderr**, while candor-ts on the identical setup reported
  *"--agents output was cut short at 4096 of 24110 bytes"*. An agent piping the contract into its context
  read a fraction of its own instructions with nothing to distinguish that from the whole document.
  (macOS never reproduced it — its pipe buffers grow past the 20 KB payload — which is why a local check
  said the path was fine.)
  ONE check at exit rather than 148 at the call sites: `PrintStream`'s error flag LATCHES, so a shutdown
  hook catches a failed write anywhere in the run, and guarding call sites individually is how 147 of
  them would have stayed unguarded. `--agents` keeps its own more specific message and suppresses the
  generic one. **Exit 0 is deliberate** — `candor-java … | head` must not be a failure; the reader
  leaving is not our error, but the truncation has to be stated. Verified to fire on a bulk scan report
  into a closing pipe and to stay silent on the same scan to a normal sink.


- **The self-gate now holds BOTH halves of the product.** `.candor/policy` gains ten AS-EFF-009
  `forbid` rules — model may not reach back into the engine, `verify` (the dynamic oracle) may not
  import the analyzer it audits, `Query` may not reach analysis internals. Each measured at 0
  violations before being written, and the gate proved live by inverting one (79). candor shipped an
  architecture gate and had never pointed it at candor; `containment` appeared in smoke tests only as
  a query verb. Writing it also surfaced a spec limitation — `forbid` cannot express a permission, so
  a leaf package can only be protected by an enumerated list that rots (filed in the umbrella backlog).
## [0.28.2] — 2026-08-15

_A cardinal-sin fix. 0.28.1's body-less-declaration pass reopened, in two shapes, the hole it was
written to close — both found by a max-effort review of that patch, both live on npm and crates.io
until this release. The spec floor is unchanged at 0.28._

- **jbang catalog pinned to v0.28.2** — it names a published artifact, so it moves after the release.

- **The self-gate's exit-2 branch is gated on the Exec verdict.** It fired before the subprocess check
  was reported, so an ESTABLISHED violation was announced as "could not evaluate" and the FAILED line
  below it was unreachable — the could-not-evaluate collapse this release fixed, inverted.

- **Version-aligned only, no functional change.** The cardinal-sin fix this release carries is in
  candor-ts; `release-preflight` [4] requires every engine's build version to agree, so this arm
  moves with the family. The spec floor is unchanged at 0.28.

## [0.28.1] — 2026-08-15

_Post-release review fixes. 0.28.0 shipped, then a high-effort review of that work found
defects in it — three of them a defect of the same class as the fix that introduced them. The
spec floor is UNCHANGED at 0.28: no contract moved, so this is a build-version patch._


- **jbang catalog pinned to v0.28.1** — it names a published artifact, so it moves after the release exists.
- **The README-version gate fired on the very next release, which is the point of it.** `release-stage.sh` bumped `build.gradle.kts` to 0.28.1 and left `## Status` at 0.28.0 — the same
  drift that reached `v0.19.x`, caught this time in CI instead of nine releases later. The umbrella's
  `release-stage.sh` now stages that line too, so the gate is the backstop rather than the process.

- **Review follow-ups on the self-gate.** Five, none of them green-when-it-should-be-red, all of them
  the gate misreporting or resolving the wrong thing: the jar was picked **newest-by-mtime** across
  every version in `build/libs`, so a refreshed older `-all.jar` would have run a STALE ANALYZER over
  fresh classes (now named from the project version); **exit 2 was reported as a violation** and
  collapsed to exit 1, when it is the ⟨0.21⟩ *could not evaluate* verdict and this codebase treats that
  distinction as load-bearing (preserved as 2 — and the same collapse was in candor-ts's and
  candor-swift's self-gates, fixed there too); the advisory trim `^    \`` also swallowed the ⟨0.23⟩
  **`interfaceUnion` rows**, which name synthetic entries that MATCHED a policy rule, so a chained-dep
  dispatch surface reaching a denied effect reached CI as a bare count; a declared method that gains an
  **overload** becomes parameter-qualified and was reported as STALE with the opposite remedy; and the
  workflow's block comment still described the excluded-package arrangement this rework deleted.

- **`## Status` in the README said `v0.19.x`** — nine releases stale, because every bump edited the
  spec number on that exact line and nothing gated the version half. Now `v0.28.0`, and `test/smoke.sh`
  derives the expected version from `build.gradle.kts` so it cannot rot again (falsified).

## [0.28.0] — 2026-08-14

- **jbang catalog pinned to v0.28.0** — the `script-ref` names a published release artifact, so it moves
  after the release exists, never with the version bump.

- **Self-gate: the two subprocess METHODS are declared, not the package they live in.** The old half (1)
  proved the analyzer core clean by copying `build/classes` and DELETING `io/poly/candor/verify` — carving
  the Exec exemption out a whole PACKAGE at a time, so every class in it sat outside the Exec gate while
  half (2) asked only about Net/Db/Ipc. Now the whole tool is scanned with nothing excluded under
  `deny Net Db Ipc`, plus an assertion that the Exec methods are exactly `Candor.main` and
  `verify.VerifyCli.main`. A new subprocess anywhere fails, and so does a declared entry that STOPS
  performing Exec — a stale exemption is a gate that has quietly stopped asserting. The policy string got
  weaker and the gate got stronger: a policy is only as strong as the scope it is evaluated over.
- **AGENTS.md points at the umbrella**, with the jar's embedded copy re-synced in the same commit.

- **⟨0.28⟩ the third row is not the first row: `noManifest`** (SPEC §2, *"AND THE THIRD ROW IS NOT THE
  FIRST ROW — measured, two engines report it as one"*). §2's ⟨0.24⟩ table has THREE rows, and this
  engine filed the third under the first's name. MEASURED on the jar built before this change, over
  `{"candor":…,"functions":[]}` with **no `analyzed` key at all** (a pre-⟨0.21⟩ producer): `where`,
  `map`, `blindspots`, `reachable`, `tour`, `containment`, `show`, `unverified`, `fix-gate` and `gains`
  all emitted `judgedNothing: ["<path>"]`, and the `gate --report` note said the report *"declare[s]
  `analyzed.count: 0`, i.e. they JUDGED NOTHING"*. **The report declares nothing.** The hedge is the
  right DIRECTION — row 3's own instruction is *no manifest, no claim* — but the disclosure was false,
  and this family rates a false disclosure worse than a missing one (§3.4's `net-partner` finding: an
  engine reported "ignoring unknown config key" *while honouring it*). It was also a hole in ⟨0.28⟩'s
  own pin, which defines `judgedNothing` as *reports declaring `analyzed.count: 0`*: filing row 3 there
  made one key mean two things and lost the distinction the table exists to draw.

  Row 3 now carries its own SPEC-pinned key, `noManifest: ["<report path>", …]`, everywhere the caveat
  rides — `ReportCompleteness.writeJson` (so every descriptive verb, the Rung A caveat document, the
  advisory verbs and `gains`' `baselineNoManifest` get it from one place), its own clause in the
  `⚠ INCOMPLETE` banner, its own per-report line, its own `advisoryJudgedNothingNote` paragraph with
  `ok` still withdrawn, and its own `gate --report` NOTE. It raises `incomplete` like its siblings, is
  omitted when empty, and — like `judgedNothing` — reaches `mustHedge()` and **not** `incomplete()`, so
  no exit code moves. The stopgap wording that made the old sentence merely *truthful*
  (*"`analyzed.count: 0`, or no manifest at all"*) is gone: row 1's note is back to the precise claim it
  can support, and row 3 has its own.

  **THE SPLIT ADDS A PREDICATE, IT DOES NOT INVERT ONE.** `Loader.claimsToHaveJudgedNothing` is not only
  a disclosure predicate: `Loader.loadCrossDeps` reads it to decide COVERAGE (`depCoveredPkgs`, the set
  that silences the κ ledger's `invisible` hedge) and `gate --report` reads it through
  `Query.Envelope`. An absent manifest must keep granting NONE — that is row 3's own instruction — so
  making it answer `false` for a manifest-less report to fix the LABEL would have turned every
  pre-⟨0.21⟩ report into a covered one: a silent under-report introduced by a disclosure fix. A second,
  disclosure-only `Loader.hasNoManifest` chooses the KEY for a hedge that was already happening, and a
  test asserts the coverage predicate is unmoved (the mutant that inverts it fails there, in
  `StaleDepTrustTest`'s shape table, and in the legacy-bare-array row).

  **BOTH CONTROLS ARE ASSERTED.** Row 1 (`analyzed.count: 0`) keeps `judgedNothing` and never becomes
  `noManifest` — the split goes both ways or it is a rename. Row 2 (`count: 7`, `functions: []`) is a
  legitimate all-pure claim §2 rule 3 requires a consumer to BELIEVE and MUST NOT hedge; a fix that
  hedges all three has disabled the feature rather than implemented the rule (over 1997 JVM dependency
  jars, a predicate keyed on `functions` being empty withdraws 104 real claims to catch 6). Four new
  JUnit tests and seven new `test/smoke.sh` rows; measured before/after across ten verb invocations per
  row, the row-2, manifest-less-with-entries and intact-report output is **byte-identical**, and row 1
  changes only in the tightened prose.

- **⟨0.28⟩ the BASELINE locator's expansion is guarded on the scan side, and the report sink's OWN
  sidecar writes are part of the sink** (SPEC §3.3.1 (3), *"AND AN INPUT LOCATOR NAMES A SET — COMPARE
  THE EXPANSION, NEVER THE TOKEN"* / *"THE SIDECARS EXPAND TOO"*). Two measured defects, both live at
  HEAD on 2026-08-12. (1) `checkBaseline` answers the ⟨0.16⟩ pure→effectful ratchet FROM the baseline's
  `.callgraph.json` sidecar while `runInputs` registered only the token the operator typed — so
  `CANDOR_BASELINE=base.json candor cls --json base.callgraph.json` wrote the report OVER the ratchet's
  sidecar (98 → 1180 bytes), read the wreckage back and blamed it ("corrupt/unreadable") at exit 2;
  the `.candor/config` `baseline` spelling destroyed it identically through `--gate-json` (98 → 326,
  the armed verdict where the callgraph belongs). `runInputs` now registers each report-shaped input
  (baseline and deps, both spellings) with its on-disk §2.2 sidecars via `Loader.reportSidecarSegments`
  — the `gate` exclusion rides along, so `<stem>.gate.json` stays a permitted sink. (2) A file-mode
  `--json <stem>` also WRITES `<stem>.callgraph.json`/`<stem>.hierarchy.json`, and only the token was
  compared — so `CANDOR_BASELINE=base.json … --json base` replaced the ratchet's sidecar with the
  CURRENT call graph at a success exit (the exact defect candor-scan fixed as `baseline_artifact_files`,
  one spelling over): the next run gates against a baseline half it never produced.
  `refuseJsonOverAnyInput` now compares the sink's full write set. Four `SinkArmingIntegrityTest` rows
  pin it on bytes (three fail at the parent commit; the drifted-code fixture exists because an
  identical tree made the byte assertion vacuous — measured on this test's first draft).

- **⟨0.28⟩ `containment` emits `layerPrefix` when, and only when, a prefix was actually collapsed**
  (SPEC §6.1, *"`layerPrefix` IS THE ONE THAT MUST CHANGE"*). The key was emitted UNCONDITIONALLY —
  `"layerPrefix": ""` when nothing was collapsed — while the other three engines emit no such key at
  all: a divergence a consumer sees, and the present-but-always-empty shape `field_audit.py`'s header
  documents. Absence now means no prefix was collapsed (§2's omit-rather-than-guess); the field still
  carries the collapsed root verbatim whenever there is one, where it is load-bearing (`owner` and
  `placement` are layer names relative to it). A run that collapses a prefix is byte-identical to
  before. Pinned by conformance PART 45 (both directions, plus the answered-document control) and
  `LayerPrefixConditionalTest`.

- **⟨0.28⟩ `unverified`/`fix-gate` answer a judged-nothing report with the pinned caveat, not
  `{"ok": true}`** (SPEC §2, *"AND HERE IS WHAT THE TRAVELLING CAVEAT IS CALLED"*). Measured via
  candor-spec's key-shape harvest over a ⟨0.21⟩ Row-1 report (`functions: []`, `analyzed.count: 0` —
  the facade artifact): both verbs answered `ok: true` at exit 0, stdout `"… PROVABLY clean ✓"` / `"no
  … crossings ✓"`, while this engine's own `where`/`map`/`blindspots` hedged over the same bytes and
  rust/ts/swift all withdraw `ok` there. `advisoryAnswer` now reads the whole `ReportCompleteness`
  (count-0 and unreadable-sibling causes included): `ok` is omitted, `incomplete: true` +
  `judgedNothing` (an ARRAY of report paths) ride the document through the same `writeJson` the
  descriptive verbs use, the ✓ ticks are withdrawn on the human channel, and `whatif` takes the same
  arm. Exit codes are UNCHANGED (⟨0.24⟩: count-0 is *"a disclosure, not an exit code"*) — byte-verified
  old-jar-vs-new over intact and armed states in every mode; an intact report's output is
  byte-identical. Also: a locator-rule-2 path that does not exist on disk is the pre-scan case, not an
  `unreadable` report — absent input no longer hedges an answer the caller already fails loudly on.

- **⟨0.28⟩ `gate --report`: the input guard covers what the locator EXPANDS to** (SPEC §3.3.1 (3),
  *"AND AN INPUT LOCATOR NAMES A SET — COMPARE THE EXPANSION, NEVER THE TOKEN"*). The guard compared
  `--gate-json` against the raw `--report` token while the loader reads the token's expansion, so
  `gate --report r --policy P --gate-json r.app.jvm.json` destroyed the operator's report at exit 2 —
  measured, with the diagnostic blaming the report ("object has no 'functions' array") for the
  corruption the run inflicted — and the no-`--report` discovery spelling destroyed the discovered
  `.candor/` report identically. The §2.2 sidecars are covered too: `--gate-json <the callgraph>` wrote
  a REAL verdict over the pair's other half at a success exit. `Query.gateReportInputFiles` enumerates
  the exact files by the loader's own rule (`locatorReportSet` + `Loader.reportSidecarSegments`), kept
  adjacent so guard and loader cannot drift; `<stem>.gate.json` stays a permitted sink (the
  beside-the-report verdict layout), pinned by the control test.

- **⟨0.28⟩ `gains` carries the ⟨0.21⟩ completeness manifest too, on BOTH SIDES** (SPEC §2, *"AND THE SAME
  MUST CARRIES THE ⟨0.21⟩ MANIFEST, WHICH IS THE STRONGER CAVEAT AND THE ONE THAT DOES NOT TRAVEL"*). This
  verb has carried the current report's `coverage` ledger since ⟨0.15⟩, for the reason §2 gives — a *no
  gains* over an uncovered dep reads clean with false confidence. Measured, the same verb, on the same
  report, in the same output, dropped `unanalyzed`: `coverage.uncovered` says *I could not see into this
  dependency*, `unanalyzed` says *I could not read this file of your own code*, and `analyzed.count: 0`
  says *I judged nothing at all*. The mechanism was already here and pointed at the weaker field, so this
  reuses the one completeness reader the descriptive and advisory verbs share. **Both sides, disclosed
  separately**, because a gains answer rests on two reports that fail differently: an incomplete CURRENT
  (`incomplete` + `unanalyzed`/`judgedNothing`) means the `gained` set may be **short** — new capability
  the reader is not being told about; an incomplete BASELINE (`baselineIncomplete` +
  `baselineUnanalyzed`/`baselineJudgedNothing`) means the comparison **floor** is soft, so the
  existing-vs-new `origin` split this verb exists for is unreliable. One combined flag would say
  *something here is incomplete* and leave a supply-chain reviewer unable to act; the prefixed names are
  candor-rust's (fe5d831), and the shape mirrors the one already used for the weaker caveat (`coverage`
  for the current, `coverageDelta` for the difference). **JSON-only and verdict-preserving**: the human
  `fn\teffect` TSV is a pinned consumer surface and stays byte-stable, exit codes do not move anywhere
  (`--strict` still keys on the gained set alone), and two INTACT reports produce byte-identical output —
  the control that caught candor-rust's BTreeMap re-sort and this engine's own `Map.of` salting. Closes
  the last open cell of the §2 re-disclosure MUST here (conformance PART 39 (ii): candor-java SKIP → PASS).
- **⚠ ⟨0.28⟩ the DESCRIPTIVE query verbs carry the ⟨0.21⟩ completeness manifest too** (SPEC §2, which
  widens the re-disclosure MUST from *"a verb whose VERDICT could change"* to **"any verb whose output
  could be read as a negative finding about the code — a verdict, an empty result set, or a zero
  count"**). The engine's completeness reader was written for the narrow reading and only the
  `ok`-answering advisory verbs were ever sent back for it. Measured on the previous build, over a report
  declaring `analyzed.count: 0` and a non-empty `unanalyzed` — the standard post-failure artifact since
  the arming rung, i.e. what is on disk after a failed run — `blindspots` answered
  `{"sources":[],"totalUnknown":0}`, `map` `{}`, `where Fs` `{"directly":[],"inherited":[]}`, `reachable`
  `{"entryPoints":0,"effects":{}}`, `containment` `{"contained":[],"ambient":{}}` and `tour`
  `{"reaches":[]}`, all at exit 0 with no hedge on either channel: *no blind spots*, out of a report whose
  own manifest names a file it could not read. A consumer could not tell *nobody performs `Fs`* from
  *nothing was examined*. All six now carry `incomplete: true` + the manifest on `--json` and an
  `⚠ INCOMPLETE` note above the answer on stdout, and the reassuring sentences that ARE the all-clear in
  English ("no blind spots", "nothing hidden", "no regressions ✓") are withdrawn with them. **Exit codes
  are unchanged everywhere** — this is a caveat, not a refusal (verified over 440 (state × verb × mode)
  cells). Two additions make it work: `analyzed.count: 0` is now a SECOND trigger beside `unanalyzed` (a
  report that judged nothing carries no manifest — there is no unread FILE to name — so the reader saw a
  complete report and every verb answered over it just the same), decided by the SHARED
  `Loader.claimsToHaveJudgedNothing` that the chained-dep join and now the `gate --report` route both use;
  and it reaches the two DISCLOSURE channels only — ⟨0.24⟩ ruled count-0 explicitly the other way for exit
  codes, so `unverified --strict` / `fix-gate --strict` are untouched over a facade report, and the note
  says so rather than sending the reader to a CI job that will pass. `containment <baseline>` folds in the
  BASELINE's manifest as well: its answer is a difference, unsound if either side is partial and in
  opposite directions (a missed leak vs a fabricated one, at exit 1). **`show` is deliberately NOT
  hedged** — its document is a top-level JSON array with nowhere to carry a key, and fixing only its human
  channel would move the false all-clear rather than remove it; it needs a shape ruling.
- **`containment <baseline> --json` has a stable key order.** It was built with `Map.of`, whose iteration
  order is salted per JVM: eight runs of the identical command gave `{cleanups,leaks}` six times and
  `{leaks,cleanups}` twice. A machine document whose key order changes between runs cannot be diffed. Now
  `leaks` then `cleanups`, matching candor-rust.
- **⚠ ⟨0.28⟩ `callers` discloses unanswerability in the MACHINE channel, not just in stdout prose**
  (SPEC §3.3.1). Over an armed pair — report armed, sidecars deleted by the rung below — `callers <f>
  --json` printed `{}` at exit 0 while the human arm correctly said "no call graph in the report".
  Human-fine, machine-silent, which is the split that makes a defect a cardinal sin. A consumer reading
  `direct`, or defaulting it (the fail-open idiom ⟨0.24⟩ names on every key in this format), was told
  NOBODY CALLS this function: a blast radius of "safe to edit" over a pair whose honest answer is "this
  run judged nothing". The sidecar rung did not create the hole — an absent sidecar has always answered
  this way — it aimed traffic at it, by making no-sidecar the standard state after a failed run. Both
  channels now fail closed: the document carries `{"of": […], "unanswerable": "<why>"}` **and** the exit
  is 2. §3.3.1 permits either, but each alone leaves a naive reader exposed — the key alone still lets
  `d.get("direct", [])` read as a determined negative, and the exit alone leaves a JSON consumer holding
  `{}`. **Only "no graph at all" is unanswerable**: a function with genuinely no callers over a complete
  graph still answers `direct: []` at exit 0 (a determined negative — withdrawing it would be the mirror
  defect), and a name absent from a real graph is still the `no function matching` error at exit 2. The
  MCP surface inherits it: `run_query` sets `isError` on exit ≥ 2. Conformance PART 37 (e).
- **⚠ ⟨0.28⟩ the §2.2 sidecars go with the armed report — deleted, not emptied** (SPEC §3.3.1). Arming a
  `--json <file>` report left `<stem>.callgraph.json` and `<stem>.hierarchy.json` live beside it: a pair
  that contradicts itself, with no provenance on the sidecar to arbitrate. Not decorative here, because
  `callers`/`whatif`/`rewire` are answered FROM the callgraph — a currently-pure function is absent from
  the report by §2 rule 3, so only the sidecar records it. Measured: baseline `f` pure, reached by `g` and
  `main`; the new version gives `f` an effect and adds a caller `h`; the run exits 2 on an unknown flag —
  and `callers f` answered *"reached by 2 function(s) (the blast radius if it gained an effect): g, main"*,
  exit 0, with `h` missing. Confident, labelled the blast radius, and wrong; an agent reads it as
  safe-to-edit. It now discloses "no call graph in the report", and a recovering run answers all three.
  Deleted rather than `{}` because ⟨0.24⟩ has already ruled empty ≡ absent ≡ unparseable for a sidecar,
  so `{}` is a file this family has declared meaningless. **`<stem>.gate.json` is deliberately NOT taken**
  — it is the verdict sink's own document, separately armed, and a consumer that reads a missing verdict
  as "nothing to report" goes green. The input exemption covers the sidecars too: one that names a
  `CANDOR_DEPS` report, a `--policy` or the discovered config is left in place and disclosed. Conformance
  PART 37 (d).
- **⚠ ⟨0.28⟩ never reached the `gate --report` verb.** The rung landed on the scan CLI and nowhere else, so
  the route a CI job uses when it scans once and gates many times kept last-wins: `gate … --gate-json A
  --gate-json B` exited 1, wrote the red verdict to B, and left A holding a pre-seeded `{"ok": true}`.
  Found by a release panel the same day the rung was written. Conformance PART 36 (b21) pins it, with a
  firing control so the row cannot pass vacuously.
- **⚠ The §3.3.1 (2) input exemption took the whole run down.** Refusing a sink that names an input having
  written nothing is right for THAT PATH — but every other named sink still has a reader, and a `-` among
  them has no input to destroy. Measured: exit 2, the policy correctly intact, and an innocent second sink
  still publishing a previous run's green. The exemption is now scoped to the offending path (b22).
- The duplicate case is decided BEFORE the single-sink guard, which acts on the last sink alone and was
  exiting on it before the stream could be told anything (measured: exit 2, stdout zero bytes).

- **⟨0.28⟩ a repeated `--gate-json` is refused, and every path named gets the refusal** (SPEC §3.3.1).
  Before this rung the last sink won and the first was left exactly as found, so a previous run's
  `{"ok": true}` survived a gate that FIRED — the ⟨0.27⟩ stale green reached by a spelling nobody had
  considered, and worse than the case arming was built for: the run did not fail, the gate did fire, and
  the operator's own command named the path that lies. Two spellings of one path stay ONE sink, and a sink
  that is an input is still refused having written nothing.
- **The mostly-Unknown note stops naming a cause it cannot know.** `tour --report R` reads a report it did
  not produce, so "missing project config" was a guess about a build it never ran; it now points at the
  reasons the report records. Four-way, pinned by conformance PART 4l — which until now checked the COUNTS
  only, which is how all four engines drifted here without anything noticing.
## [0.27.0] — 2026-08-07

- **The jbang catalog pin moves to 0.27.0**, after the release it names exists. 0.24 shipped a jbang
  pin to a release that did not — which is why the pins move in a separate, later step.





- **…and the guard now enumerates a dep directory exactly as the LOADER does.** The first repair
  registered the directory's files with a FLAT read beside a RECURSIVE loader walk, so a report one
  level down stayed unguarded — and for `--deps`, which writes one subdirectory per `name@version`, the
  nested layout is the ORDINARY one. A guard that enumerates differently from the loader guards a
  different set of files. One enumeration now serves both.
- **⚠ A `--gate-json` sink INSIDE a `deps` DIRECTORY destroyed the operator's dep report.** `deps`
  accepts a directory — `--workspace` writes `.candor/deps/` and hands that back, so it is the common
  spelling — and the loader walks it and reads each report inside. The §3.3.1 sink-over-input guard
  registered only the DIRECTORY, which never equals a file within it, so `--gate-json <depdir>/lib.json`
  was unguarded: arming destroyed the report, the run chained the wreckage and exited 0 with `ok: true`
  written over the input. All four engines. The FILE spelling of this channel had been guarded for a
  release; the directory spelling had not, and no row posed it. Now pinned by conformance PART 36 (b14),
  which asserts both the refusal AND that nothing was written.
- **The `gate` verb arms its `--gate-json -` stream sink, and one sink is written once.** Arming was
  wired into the SCAN pre-pass only, so on the supply-chain surface an exit-2 during argument parsing
  left stdout EMPTY while the same verb refusing later streamed the document — one operator mistake,
  two answers, decided by how early it was caught. Separately, `--json --gate-json -` names ONE artifact
  twice and both were written, putting two concatenated JSON objects on a stream SPEC §3.1 requires to
  carry the fail-closed document "exactly once, as the streams only content". Both fixed; conformance
  PART 36 gained rows (b4)-(b6), which is why they were found at all.
- **⟨0.27⟩ The three verdict-document cells (SPEC §3.1/§4, conformance PART 36).** (1) The composed
  document no longer carries `refused`/`reason` beside `violations` — the refusal document's
  discriminator must not ride a verdict; the disclosure is `unevaluated` (this engine already listed
  every rule; an unreadable policy now gets one whole-file entry instead of an empty list). (2) The
  stream sink: `--gate-json -` gains a shutdown-hook analog of arming, so ANY exit-2 cause (an unknown
  flag, a broken config, a crash) leaves the fail-closed refusal as stdout's only content instead of an
  empty stream. (3) `zeroMatch`: the §4 zero-match list now rides the verdict document on BOTH routes,
  code-point sorted (`Query.BY_CODE_POINT`) and deduplicated; it was stderr-only.

- **⚠ `"(?U)\\s+"` written as `"(?U)\\s+"` — one backslash — made the sink guard blind to a TAB.** In a
  Java string literal `\\s` is JEP-368's SPACE escape, so the guard's regex was `(?U) +`. A
  `policy\\tgate.policy` config was read fine by the real loader and not recognised by the guard, so
  `--gate-json <that policy>` destroyed it and the run exited **0 with `"ok": true"`** while the gate was
  live. The `deps` split had the same escape and covered no dep after the first.
- **The guard now calls the engine's own config loader instead of re-deriving it.** That is the fix for
  the class rather than for the three instances: the hand-written pre-pass also computed the config's
  home directory as parent-of-parent unconditionally (the loader only steps out of a trailing `.candor/`
  segment, so an out-of-tree `CANDOR_CONFIG` anchored one level too high and the guard protected a path
  the run never reads), and split `deps` on the path separator alone. A second parser is a second set of
  holes.
- **⚠ The `gate` verb never read the config-declared `policy` at all** — rust, ts and swift all do, so a
  checked-in `policy` key gated in three engines and refused with "a policy is required" here: a 3-vs-1
  split on the family's own "one config, one meaning" claim, on the supply-chain surface. Caught by a
  new conformance row whose *control* — assert the config policy GATES before asserting anything about
  the sink — is what found it.
- **`trimUnicode` named U+00A0 and missed the rest of `\\p{Zs}`.** `policy gate.policy\\u202F` refused at
  exit 2 here while four engines trimmed it and ran; and a LEADING no-break space left an empty first
  token, so the key became `''` and the whole line vanished as "unknown config key" — a `policy` line
  silently dropped and a MISMATCHED `engine` pin silently passed. Now the whole space-separator category.
- **The scan target may appear anywhere in argv**, matching the other three engines.

- **⚠ The `gate` verb got none of the ⟨0.27⟩ guard, so the reference engine still reproduced §3.3.1's own
  worked example.** `gate --report R --policy P --gate-json P` exited **0 with `"ok": true`** after
  overwriting `P` (control, separate sink: exit 1) — the supply-chain surface, the one a consumer points
  at a report someone else produced. The sweep touched `Candor.java` and skipped `Query.java`. It also
  still armed mid-flag-loop, so an unknown flag BEFORE `--gate-json` left the previous run's green while
  the same mistake spelled the other way wrote a refusal.
- **⚠ The collision guard keyed on the FLAG, so a policy from `.candor/config` was invisible to it** —
  the checked-in form, i.e. the one CI actually uses. `--gate-json <that policy>` destroyed it and exited
  0 with `"ok": true`, in all four engines. `Config`'s own ⟨0.24⟩ note forty lines away says exactly this:
  *"a policy does not change what it is according to how the operator handed it over."* The guard now
  enumerates every channel — flag, env, the config's `policy`/`baseline`/`deps`, `CANDOR_DEPS`, and the
  config file itself — reading the config leniently so it cannot pre-empt the real load's refusal.
- **⚠ `--gate-json` before the target left a stale green.** `rejectUnknownFlag(args[0], …)` ran before the
  pre-pass and java's grammar forced the target into `args[0]`, so `candor --gate-json G <target>` exited
  2 as an "unknown flag" with yesterday's verdict still at `G`. The target may now appear anywhere in
  argv, matching rust, ts and swift — one contract, four grammars is what this family exists not to be.
- **The `(?U)` whitespace fix stopped one line short and became a FALSE REFUSAL.** `engine<NBSP>java<NBSP>v0.27.0`
  — a correct qualified pin — still reached `addEnginePin` as one token and failed MALFORMED, so this
  engine exited 2 where the other four exited 0; the same for a trailing NBSP on any value, since
  `String.strip()` uses `Character.isWhitespace`, which excludes U+00A0 by definition. Fixing a fail-open
  by breaking a working config is the mirror defect, not a stricter reading. `deps` values stay
  ASCII-split: those are PATHS, and a path may legitimately contain a non-breaking space.

- **The gate verdict could be written over the gate's own inputs.** `--policy P --gate-json P` armed the
  refusal over `P`; the now-JSON policy parsed as zero rules and a run that exits 1 on the same code
  exited **0 with `"ok": true`** — an all-clear produced by deleting the question. The reference engine
  had no guard for this at all. Now refused (exit 2, nothing written), with sameness resolved as
  artifacts (device+inode, symlinks, `./` spellings) rather than path strings, and `.candor/config`
  refused as a sink by shape wherever it is.
- **Arming depended on argv ORDER.** It happened mid-flag-loop, so `--gate-json G --frobnicate` wrote a
  refusal into `G` and `--frobnicate --gate-json G` left the previous run's green there — the operator's
  intent identical in both. A pre-pass now learns the sink before anything can exit or write.
- **A NO-BREAK SPACE hid a config key.** `String.split("\\s+")` is ASCII-only in Java, so
  `engine\u00A00.26.0` became one token, was reported as an "unknown config key 'engine '", and the pin
  went silently unenforced while a MISMATCHED version passed at exit 0 — a false disclosure over a
  fail-open. Now `(?U)\\s+`, matching the other four engines.
- **A chained dep report with no `functions` was skipped in silence** — it grants no coverage, so every
  call into that dep reads pure, and the operator who configured it saw no sign. Now named on stderr
  (sidecars, which legitimately have none, stay silent).


- **The reference engine was the sole non-conformer on the pin, 5-to-1.** `engine 0.26.0 oops` beside a
  valid `engine java v0.27.0` exited 0 here and 2 everywhere else: precedence returned the qualified pin
  without ever looking at the unreadable unqualified line, so its malformedness never reached a verdict.
  §3.4 says an unqualified line "is yours to read, and MUST be MALFORMED if it is unreadable" —
  precedence decides which *version* applies, not whether a line you were supposed to read parses.

- **A baseline DECLARED in `.candor/config` but missing is now exit 2, not a green pass.** An adopter
  review measured this as the second-likeliest first-commit mistake (`.candor/` committed, the baseline
  not) and found every engine printing a note and exiting **0** — the gate quietly not gating. The split
  is by SOURCE, because the same absence means two different things: `CANDOR_BASELINE` is set
  unconditionally by the adopt workflow, so a path that is not there means "the ratchet is not adopted
  yet" and stays a note; a checked-in `baseline` line DECLARES that this repo has one, so an absent file
  was deleted or never committed. Verified four-way: config-declared → 2, env-named → 0.


### ⚠ ⟨0.27⟩ `engine` — the engine↔baseline coupling, enforced instead of hoped for

`.candor/config` gains an `engine [<impl>] <version>` key (SPEC §3.4). A build that is not the pinned
one FAILS with **exit 2** rather than producing a verdict it cannot stand behind. Marked ⚠ because a
repo that adopts the key can now fail a run that previously passed — which is the point.

**What this adds over what already existed**, stated precisely because the first draft of this entry
overclaimed. The AS-EFF-005 path ALREADY refuses when the baseline's producing build differs from the
running one — *"an engine swap is baseline-invalidating"* — so it is not true that nothing enforced the
coupling. Three things it cannot do:

- It compares the §2.1 provenance **build id**, a git hash like `b8589ac`. A human cannot pin that, and
  there was nowhere to declare an intended version at all; a mismatch is discovered only after running
  the wrong engine.
- It lives **inside the baseline path**, so a policy-only gate — or any scan with no `baseline` wired —
  had no coupling check at all. That is the gap this closes.
- It can only **detect**. A declared pin is also an instruction: `.candor/run` and the generated CI step
  read this same key to decide which engine to *fetch*, which is what collapses the version to one place
  instead of restating it in CI YAML beside a baseline it is married to.

The two are complementary, and the pin runs **first** — at config load, before the scan — so a wrong
engine costs a message rather than a full analysis followed by a refusal.

**Two of the five verdicts must not change the exit code, and that is the design.** No pin, or a pin
naming another implementation, behaves exactly as before — the key is opt-in by construction. A pin the
running build cannot check, because a source build does not know its own release version, is
UNANSWERABLE: ⟨0.24⟩ §3.1's rule is that such a condition is disclosed and never scored, *including as
satisfied*. Failing there would break every developer on a source build; passing silently would delete
the pin exactly where nobody is watching for it.

Exit **2**, not 1: the run is unevaluable, not violating, and a machine consumer must not read "I could
not trust this result" as "your code broke a rule".

An unreadable pin (`engine latest`, a bare `engine`) also exits 2 rather than being skipped as a
malformed line. **This is the one place the §6.2 warn-and-skip posture inverts**, and getting it wrong
was the first defect here: every other malformed line in this file warns and skips, which is right for a
key that ADDS something — a bad `net-partner` costs one host's classification. Skipping a PIN hands the
enforcement site "absent", and absent passes, so a pin the operator could not spell would have become a
guard they believed was on. The parser's first draft made it worse: `engine 0.26.0 oops` was keyed on an
implementation named `0.26.0`, where this engine never looks.

**Two more ways a written pin could stop being a pin, found by adversarial review after the above:**
duplicate lines for the same key were plain last-wins, so `engine java 0.26.0` followed by
`engine java 0.27.0` discarded the operator's first line and exited 0 MATCH; and trailing junk was
dropped in the *qualified* arm only, so `engine java 0.26.0 0.27.0` silently pinned 0.26.0 while the
unqualified spelling of the same mistake correctly refused. Conflicting duplicates are now MALFORMED
(quoting both lines back — two lines disagreeing about which engine to run is not a preference to
resolve), and trailing junk is MALFORMED in both arms. An identical repeat stays a harmless no-op.

**A limitation the pin cannot see, stated rather than implied:** `build.gradle.kts` bakes
`release = project.version` into *every* build, so a jar built from an unreleased working tree reports
the release version and satisfies a pin naming it. The pin therefore distinguishes RELEASES, not builds;
the §2.1 provenance build id is what separates those, and the AS-EFF-005 path already compares it. An
earlier draft of this entry claimed source builds land in UNDETERMINED — they do not.

**`gate --report` discloses the pin without enforcing it.** It applies a policy to a report it did not
produce, so refusing because this build is not the pinned one would fail a valid evaluation. But policy
semantics move with engine versions (⟨0.24⟩ could turn a green gate red), so a mismatch now prints one
line saying the verdict stands while the semantics applied are this build's. Same posture as the
UNDETERMINED pin: say it once, change nothing.

The qualified form (`engine java v0.27.0`) exists because the family versions as a LADDER, not in
lockstep — one engine may lead a rung, so a bare version in a polyglot repo would fail whichever engine
had not caught up. A pin qualified for another implementation is ignored: one config serves the family.

There is deliberately no `CANDOR_ENGINE` env var and no `--ignore-engine-pin`. Every other key
configures what the run *does*; this one asserts what the run *is*, and an assertion an ambient
environment can switch off is not one. The deliberate act is editing the pin, in the same change that
regenerates the baseline — which is the discipline being enforced.


### ⟨0.27⟩ `resolves` — declare which optional refinement surfaces this producer computes

SPEC §2's optional per-function fields are omitted when the engine cannot determine an answer, which
means absence carries two different meanings that a consumer cannot tell apart: *"I looked and the
answer is undetermined"* and *"I do not compute this field at all"*. `resolves` is a top-level envelope
array naming the surfaces this producer DOES compute, so absence under a listed surface is a real
undetermined and absence under an unlisted one is a capability gap. Same construction as `extensions`,
different scope. A producer MUST NOT list a surface it does not compute.

### SPEC §2 `fs` — kinds travel the call graph, and one undetermined contributor suppresses the field

`fs` refines an `Fs` effect into `read` / `write`. The kinds now PROPAGATE over call edges, so a function
that reaches a writer three frames down reports `["write"]` rather than nothing. The rule that makes that
safe is the poison marker: if ANY contributing `Fs` had an undetermined kind, the whole field is
suppressed rather than emitted partially. §2 is explicit about why — *"an empty or partial `fs` would be
read as a positive claim (reads but never writes)"* — and a partial answer here is worse than none.

The recording site previously poisoned only on a cross-jar `Fs`. A LOCAL mode-dependent verb recorded
nothing at all, so a function mixing a determined write with an undetermined read reported `["write"]`:
a positive claim that it never reads, from evidence that could not support it. Now an empty kind set
poisons like an unknown one.

Pinned four-way by conformance PART 31.


## [0.26.0] — 2026-08-04 ⟨spec 0.26⟩

### the S3 Fs rule gates on the CLIENT, not the package — the first version fabricated

Review of the rule below, same day. It gated on the s3 PACKAGE, so a pure VALUE TYPE taking a `File`
matched: `PutObjectRequest.withFile(f)` is a builder that performs nothing, and it reported `Fs`
(measured: `build() -> [Fs]`). The Net rule directly above it had already learned this exact lesson —
its comment records fabricating Net on `AmazonS3URI.getBucket` — and the fix is to mirror its gate:
`Client`/`TransferManager` owners only. Pinned by a regression test.

### ⚠ κ breadth: an S3 transfer naming a LOCAL FILE is `Fs` as well as `Net`

`s3.getObject(request, File)` WRITES that file; `putObject(bucket, key, File)` READS it. The AWS service
rule returns `Net` and `Classifier.classify` returns ONE effect, so the Fs half had nowhere to go — a
`deny Fs` gate over an S3 archival path saw nothing.

**This is not the "bytes through a caller-opened handle" caveat** that keeps `serde_json::from_reader`
and `tracing_subscriber`'s File writer uncharged. That caveat holds because the caller's own `open`
already carries the Fs. `new java.io.File(path)` OPENS NOTHING in Java — it is a path wrapper, and candor
rightly treats it as pure — so the write happens ONLY inside the SDK, and charging nobody loses it.

Co-emitted the way `Llm` co-emits `Net`: `dir` is a set, so the Fs is ADDITIVE and the service rule's Net
is never displaced. Gated on the s3 service packages plus a `File`/`Path` in the DESCRIPTOR, so a
metadata call keeps its Net alone and a pure same-named value type (`AmazonS3URI.getBucket`) cannot match.

    download(c.getObject("r", new File(…)))   Net  ->  Fs + Net
    upload(c.putObject("b","k", new File(…))) Net  ->  Fs + Net
    meta(c.getBucketLocation("b"))            Net  ->  Net        (CONTROL — no File, no Fs)

commons-io was on the same filing and needed nothing: `org.apache.commons.io` already carries the
source/sink descriptor stance (File/Path → Fs, URL/URI → Net) with the pure path-arithmetic helpers
carved out.


### ⟨0.26⟩ THE HIERARCHY SIDECAR'S KEY SET IS ITS MANIFEST — both halves

SPEC §2.2 `78aad6d`. PRODUCER: `ReportWriter` emits a key for every indexed type, `[]` included.
CONSUMER: `Query.subtypeOf` is three-valued (`YES`/`NO`/`UNANSWERABLE`), and `isSubtypeOf` collapses
UNANSWERABLE to true — disclose, never drop. `getOrDefault(t, List.of())` had read an unindexed type as
"has no supertypes", a positive claim about a type nobody analysed.

MEASURED with only the sidecar doctored: one entry removed → `[]`; the whole sidecar removed → correct.
Partial information was worse than none. candor-ts behaved identically, which is evidence about the
FORMAT rather than either engine — neither had a third answer available.

## [0.25.0] — 2026-08-02

⟨spec 0.25⟩ **Floor bump only — no behaviour change in this engine.** SPEC §2 chaining rule 1 now states
that an ambiguous join key is UNIONED rather than dropped; this engine already implemented the union
(conformance PARTs 25/26 pin it four-way), so 0.25 records the contract catching up with the code. See
candor-spec/CHANGELOG.md for the measurement and the reversal note.


- **⟨0.24⟩ ⚠ …AND IT BINDS THE WITHHELD-RULE TRIGGER TOO: `ok` IS OMITTED, NOT `false`** (SPEC §3.2,
  ruled in candor-spec `142740a`). The entry below closed the INCOMPLETENESS trigger; this closes its twin.
  `4fd140c` argued the `false` deliberately and it was wrong by its own reasoning one paragraph earlier: on
  an ADVISORY verb `ok: false` asserts *"a hole exists, here it is"* — and where a rule was WITHHELD **no
  hole was found; the question was declined.** That is the fabrication mirror, which is precisely why the
  incompleteness trigger omits the field. The two triggers are the same shape and take the same answer;
  they looked different only because they were ruled in two clauses a day apart.

  **MEASURED four-way on a jar built from the previous commit**, on a report carrying `Net` + `hosts` with
  **no** `netClass` beside an `Unknown` hole, under `deny Net[unknown-host] app`, `unverified --json`:

  | engine | `ok` |
  |---|---|
  | rust | *omitted* |
  | **java** | **`false`** |
  | ts | *omitted* |
  | swift | *omitted* |

  A 1-against-3 split against a clause shipping in 0.24 — the sibling of the 2-against-2 split the entry
  below spent a round closing. (The `candor-query` on `PATH` is a 20 Jul build and still answers `false`;
  the rust engine's own tree does not — measure the tree, not the installed binary.)

  | verb (java, that fixture) | before | after |
  |---|---|---|
  | `unverified --json` | `{"ok": false, "unverified": […], "unevaluated": […]}` | `ok` OMITTED, both arrays unchanged |
  | `fix-gate --json` | `{"ok": false, "remedies": [], "unevaluated": […]}` | `ok` OMITTED, both arrays unchanged |
  | either, `--strict` | exit 2 | unchanged |
  | either, no `--strict` | exit 0 | unchanged |
  | *(prose)* | tick already withdrawn | + the sentence naming the omission |

  **ONE PATH, REUSED — `Query#advisoryAnswer` now decides BOTH triggers and writes `unevaluated` itself**,
  rather than each caller putting the disclosure in its body while the omission rule lives elsewhere. A
  trigger whose disclosure is emitted in one place and whose consequence is decided in another is exactly
  how these two clauses drifted apart: `whatif` held the first rule inline and its siblings never got it.
  `unjudged` is non-empty only when `unevaluated` is (one producer emits the per-function and the per-rule
  form), so the scoped and rule-kind refusals reach the same answer by construction.

  **THE MIRROR WAS WRITTEN AND RUN FIRST**, because the way to get a field-omitting repair wrong is to omit
  the field ALWAYS — and every absence-assert in the new class would still pass. Over a complete report
  under a fully evaluated policy both verbs still carry `ok`, in **both polarities**: `true` with nothing
  to find (exit 0) and `false` with a real hole/remedy (exit 1 under `--strict`). Asserting only the clean
  polarity cannot see a repair that deletes the field wherever a finding exists, which is the shape of the
  defect being fixed. Of the 3 new tests and 3 amended assertions, 5 fail on the previous commit; the
  mirror passes on both, which is its job. Everything else is unchanged: `unevaluated` still ships, the
  `unverified` array still names both the genuine hole and the unjudged function, `--strict` still exits 2.
  Suite 654 → 657 pass, smoke 444/444, four-way conformance OK (PART 27 R11 `advisory-bound` and
  `advisory-incomplete` OK on all four engines; R10 waived as before).

- **⟨0.24⟩ ⚠ THE OMIT-`ok` RULE BINDS EVERY ADVISORY VERB, AND THE DISCLOSURE REACHES EVERY CHANNEL**
  (SPEC §3.2, ruled in candor-spec `ec1a441`, resting on `93cef40`). `0075987` ruled it for `whatif` and
  this engine implemented it for `whatif`; `unverified`, `fix-gate` and `fix` never got it. MEASURED here
  on a jar built from the previous commit, over a release reviewer's fixture — one report declaring a
  single `unanalyzed` unit, **no holes at all**, and a `deny Net app` that nothing violates:

  | verb | before | after |
  |---|---|---|
  | `gate --report` | exit **2**, `ok:false`, `incomplete:true` + the manifest | unchanged ← already right |
  | `unverified --strict` | exit **0**, `{"ok": true, "unverified": []}` | exit **2**, `ok` OMITTED, `incomplete:true` + the manifest |
  | `fix-gate --strict` | exit **0**, `{"ok": true, "remedies": []}` | exit **2**, `ok` OMITTED, `incomplete:true` + the manifest |
  | *(prose)* | `every function in a pure/deny layer is PROVABLY clean ✓` | the tick is WITHDRAWN; the unread unit is named with its reason |

  That fixture is the sharp one and no existing test had an analogue: every prior incompleteness fixture
  pairs the unread file with something the verb DOES find, so the behaviour on *"nothing to report, but I
  could not see everything"* — the only shape where the false all-clear is the whole output — was never
  exercised. `unverified` is the sharpest verb in the family for the same reason: **it exists to say "your
  green gate is not provably green", and it was certifying a set it knows it cannot see all of.** A
  function in an unparsed file is absent from `functions`, so it cannot be enumerated as an unverified
  pass — and that absence is exactly what the verb would have to report.

  **`ok: false` is NOT the repair**, for the reason §3.2 gives in `whatif`: on an ADVISORY verb `false`
  asserts *"a hole exists, here it is"* beside an empty array — the fabrication mirror, worse than the
  silence it replaces. So `ok` is omitted, `incomplete:true` + the manifest take its place, `if (r.ok)`
  fails safe, and the verb's own array still ships (a partial answer that says it is partial beats a
  refusal). One producer for all four verbs — `Query#advisoryAnswer` — because a copy of the rule sitting
  inline in `whatif` is precisely why the siblings did not have it.

  **THE PROSE TICK IS THE PROSE `ok: true`**, and the clause requires both channels because a test that
  reads one channel is evidence about one channel: candor-rust built a mutant keeping the whole JSON fix
  and deleting only the printed line, and it survived that engine's entire suite. `fix` carries neither
  `ok` nor `--strict`, so what it withdraws is the sentence — `no policy forbids it there — nothing to
  fix` — and its hoist frontier is disclosed as the lower bound it is.

  **AND THE MANIFEST IS READ OVER THE REPORT SET THE LOCATOR NAMES**, not the one file `expandPrefix`
  picks (`93cef40`: the advisory verb's incompleteness verdict must be at least as pessimistic as the
  gate's **over the same bytes**). Measured: two sibling reports under one prefix with the manifest in the
  second — `gate --report <prefix>` exits 2 while `unverified --strict` answered clean, the same
  under-report one resolution step out. The ELEMENT rule was already right here (a member counts the
  moment it is an object, so one with no `path` still trips it) and is now pinned.

  ⚠ marks the exit code: a `--strict` CI step on `unverified`/`fix-gate` over a partially-parsed tree now
  exits 2 where it read green. That is the clause working — the green was the defect.

- **⟨0.24⟩ ⚠ AN ADVISORY VERB MAY BE LESS CERTAIN THAN THE GATE, NEVER MORE** (SPEC §3.2, ruled in
  candor-spec `4fd140c`; conformance PART 27 row **R11**). Where `gate --report` REFUSES for want of
  evidence, `unverified` now NAMES the function, `fix-gate` offers no remedy, both carry the gate's own
  `unevaluated: [{rule, why}]`, and `--strict` exits **2** to match the gate. MEASURED on this engine
  against a jar built from the previous commit, two mechanisms:

  | report | policy | `gate --report` | before | after |
  |---|---|---|---|---|
  | `hosts`, **no `netClass`** | `deny Net[unknown-host] app` | exit 2 — cannot judge `app.noClass` | `unverified` names a *different* hole and clears it | names `app.noClass` as **UNJUDGED** |
  | `Unknown` **inherited**, no reason | `deny Unknown[unresolved] app` | exit 2 — cannot judge `app.inherits` | `unverified` `ok:true`, list **empty**; `fix-gate --strict` **exit 1 + a full hoist plan** | names it; no remedy; exit 2 |

  The second row names the mechanism. There was no single bug — there was no QUESTION. The hole predicate
  asks *"does the gate PASS this while it is Unknown?"*, and both halves assume the gate reached a verdict:
  `app.noClass` carries no `Unknown` so it was never a candidate, and `app.inherits` had its narrowing FIRE
  on `reasonClassesOf`'s fail-closed `unresolved` floor — **a class derived from the very field the gate
  refused to read**. A hedge does beat a hole; a derivation is not a hedge. The reason recorded is the
  ABSENT FIELD, never the class it would have held.

  **AT SCALE, on an external corpus** — `aws-java-sdk-s3-1.12.395` (2157 entries; 696 `Net`-bearing, **689
  of them carrying `hosts`**; 821 `Unknown`-bearing), re-served with one channel dropped as a pre-rung or
  foreign producer writes it. Population = in-scope functions carrying an effect the rule names; each must
  land in exactly one of three channels, and a function in none is one nothing said anything about:

  | report | rule | | VIOLATION | UNVERIFIED pass | UNJUDGED | **in NO channel** |
  |---|---|---|---|---|---|---|
  | `netClass` present | `deny Net[unknown-host]` | before / after | 696 / 696 | 0 / 0 | 0 / 0 | **0 / 0** ← the mirror |
  | `netClass` stripped | `deny Net[unknown-host]` | before → after | 0 → 0 | 686 → 0 | 0 → **696** | **10 → 0** |
  | `netClass` stripped | `deny Net` (control) | before / after | 696 / 696 | 0 / 0 | 0 / 0 | **0 / 0** ← unmoved |
  | reason present | `deny Unknown[dispatch,unresolved]` | before / after | 693 / 693 | 128 / 128 | 0 / 0 | **0 / 0** ← the mirror |
  | reason stripped | `deny Unknown[dispatch,unresolved]` | before → after | 0 → 0 | 0 → 0 | 0 → **821** | **821 → 0** |
  | reason stripped | `deny Unknown` (control) | before / after | 821 / 821 | 0 / 0 | 0 / 0 | **0 / 0** ← unmoved |

  The 686 were not a silence but a **misattribution** — filed as passing a rule that was never evaluated.
  The 821-row is the defect with nothing left to hide behind: a whole corpus in no channel at all. The
  unnarrowed CONTROLS do not move over the same stripped bytes, so what moved is the NARROWING, not the
  stripping. **Every gate verdict is byte-identical across the change** — this moves what is disclosed,
  never what is decided.

  ⚠ marks the exit code: a `--strict` CI step on `unverified`/`fix-gate` that read green (or amber at 1)
  over a report `gate --report` refuses now exits 2. That is the row working — the green was the defect.

- **⟨0.24⟩ `whatif` QUOTES THE OPERATOR'S OWN RULE, AND NAMES THE NARROWING IT COULD NOT EVALUATE**
  (SPEC §3.1, candor-spec `6f30540` + its correction `901f14d`). `whatif` REBUILT the rule it printed, from
  `scope` plus the effect being ASKED ABOUT rather than the rule's own set. MEASURED on this engine, and
  every row names a rule nobody wrote:

  | written | printed back |
  |---|---|
  | `deny Unknown[reflect] app` | `deny Unknown app` |
  | `deny Net[unknown-host] app` | `deny Net app` |
  | `deny Net Db  app  # keep the app pure` | `deny Net app` |

  The first two are the sharp ones — **a NARROWED rule shown as the WIDE one, in the verb an agent reads
  BEFORE editing**, so the operator's own scoping is invisible at exactly the moment they are deciding
  whether it protects them. The third has no filter in sight and the same root cause: rebuilding from the
  question dropped the operator's other denied effect too.

  **AND THE ORDER MATTERED, which is why the second half is not optional.** Quoting the raw line while the
  verdict stayed filter-blind would be *worse than the bug* — the same unconditional "WOULD VIOLATE", now
  attributed to the narrowed line, reading as though candor had evaluated a filter it did not. `whatif` asks
  about an effect the code **does not have yet**, so a `Net[dest…]`/`Unknown[class…]` filter quantifies over
  the class of something that does not exist: there is nothing to match and the question is genuinely
  unanswerable. §3.1's rule for exactly this shape is that **an unanswerable condition is DISCLOSED, never
  scored as a failed one** — so the verdict stays fail-closed (a pre-edit gate must not guess which class the
  edit lands in) and the condition rides beside it, per-violation, in **both** channels:

  ```
  [AS-EFF-006] `app.nat`  (rule: `deny Net[unknown-host] app`)
      …IF the `Net` you introduce reaches destination class unknown-host.
  ```
  ```json
  "violations": [{"fn": "app.nat", "rule": "deny Net[unknown-host] app",
                  "conditional": "the `Net` you introduce reaches destination class unknown-host"}]
  ```

  This does **not** reuse the `classNarrowingFires` predicate the sibling fix above shares: `unverified` and
  `fix-gate` read a signature that EXISTS, so their filter has something to match. `Policy#narrowingCondition`
  is the sibling for the case where it does not. **`conditional` is OMITTED when the rule does not narrow** —
  one on every violation would train the reader to ignore it — and it keys on the effect being INTRODUCED,
  never on the rule merely carrying a bracket (`deny Net[unknown-host] Fs app` asked about `Fs` charges `Fs`
  unconditionally). Verified against **candor-rust's emitted JSON**, which is the normative form here: 10
  rule/effect shapes, `rule` and `conditional` byte-identical in both the JSON and the prose channel,
  mirrors included. Pinned by `WhatifConditionalTest`.

- **⟨0.24⟩ A NARROWED RULE IS A NARROWER RULE FOR `unverified` AND `fix-gate` TOO** (SPEC §6.2, "THE GATE
  AND THE DISCLOSURE MUST APPLY THE SAME RULE, AND SHOULD SHARE THE SAME CODE"). `deny E Unknown[c…]` and
  `deny Net[dest…]` carry a class filter the gate has always honoured; the two advisory verbs beside it
  computed from the EFFECT SET ALONE. MEASURED over a report whose only hole is `native:dlopen`, under
  `deny Unknown[reflect,unresolved] app` — a layer the gate PASSES:

  | verb | before | |
  |---|---|---|
  | `gate --report` | exit 0 | correct — the class is excluded |
  | `fix-gate --strict` | exit 1 + a remedy naming it | a red CI check and a hoist instruction for a boundary the policy does not draw |
  | `unverified --strict` | exit 0, `ok:true` | the under-report, and the worse half |

  **The under-report is the half that matters.** The layer passes while carrying an `Unknown`, so it is
  exactly a PASS-but-Unknown hole — and `unverified`, the verb whose whole job is *"your green gate is not
  provably green"*, certified it clean. Its hole predicate asked `inferred ∩ rule.effects() ≠ ∅`, saw the
  rule name `Unknown` and the function carry `Unknown`, and concluded the gate would catch this one; the
  gate, applying the filter, did not. **Both halves are one defect and are fixed in one change** — the
  narrowing is hoisted out of the gate into `Policy#classNarrowingFires` and all three call sites share it.
  MEASURED AT SCALE on this engine's own 407-function report (72 `Unknown`-bearing functions), where the two
  channels must PARTITION that set — a function either violates the rule, or passes it while `Unknown`:

  ```
  deny Unknown[reflect,unresolved]    gate 44 + unverified  0 = 44  →  44 + 28 = 72
  deny Unknown[indirect,unresolved]   gate 34 + unverified  0 = 34  →  34 + 38 = 72
  deny Unknown[dispatch,unresolved]   gate  0 + unverified  0 =  0  →   0 + 72 = 72
  ```

  The last row is the defect in one line: a wholly green gate over 72 unproven `Unknown`s, with not one word
  said about any of them. **The gate verdict is byte-identical across the change** (44/44, 34/34, 0/0) — this
  moves what is DISCLOSED, never what is decided; unfiltered rules and the `Unknown[*]`/`Unknown[dynamic]`
  forms do not move at all. `fix` shares the denied-layer predicate and moves with it. Two adjacent repairs
  fall out: the disclosure now quotes the rule WITH its filter (`deny Unknown[reflect,unresolved] app`, not
  `deny Unknown app` — a rule nobody wrote, and one that would not have passed), and the upgrade for an
  already-narrowed rule WIDENS the filter by the class that got through rather than appending a second bare
  `Unknown` to a rule that already names it. Pinned by `NarrowedRuleAdvisoryVerbTest` (9 tests; the mirrors —
  a policy whose classes DO cover the hole, and every unfiltered rule — assert the disclosure is still named,
  byte-for-byte).

- **⟨0.21⟩ THE COMPLETENESS MANIFEST NOW REACHES THE AGENT ACROSS THE MCP SURFACE.** candor-ts found its
  MCP `candor_gate` implementing no ⟨0.21⟩ incompleteness rule — `{"ok":true}` over a report declaring
  `unanalyzed` where the CLI exits 2. **This server exposes no gate tool at all** (four read-only queries;
  `tools/list` now asserts it), so there was no `ok` to be wrong. The sibling defect it did have is a
  silently short ANSWER: measured, two classes — one performing `Fs`, one performing `Net` with its
  bytecode major version bumped past what ASM reads — and `candor_where(effect="Net")` replied
  `{"directly": [], "inherited": []}` with `isError` unset. *Nobody performs Net*, confidently, over a
  report that names the `Net`-performing class as unread. The report already held the answer; the verb
  dropped it. Every tool response now carries the manifest as a SECOND content block (so `content[0].text`
  stays exactly the payload an agent may parse), and **not** as `isError` — a partial answer that says it
  is partial beats a refusal, and these verbs are consulted before an edit. A complete report is unchanged:
  one block, no claim. `candor_whatif` inherits the `ok`-omission below for free, since these tools shell
  out to the real CLI. `ensure_report()`'s stale-artifact rule re-verified end-to-end and holds.

- **⚠ ⟨0.24⟩ `whatif` OVER AN INCOMPLETE REPORT OMITS `ok` — it does not answer `true`, and it does not
  answer `false` either** (SPEC §3.2, candor-spec `0075987`). Measured independently by candor-rust and this
  engine: `whatif` returned `ok: true` over a report declaring `unanalyzed` units. Its `affected` set is a
  transitive-CALLER closure, so a caller in a file nothing parsed is invisible to it — the blast radius is a
  LOWER BOUND. `whatif` is not a gate, but **its `ok` reads as one**. Neither boolean is honest here:
  `ok: true` asserts nothing touched is denied over a knowingly partial set, and `ok: false` would assert a
  violation the analysis never found (the fabrication mirror). So the field is **omitted**, and
  `incomplete: true` + the `unanalyzed` manifest take its place — `if (r.ok)` gets a falsy value and fails
  safe. Deliberately NOT the gate verdict's shape (`ok:false` + `incomplete:true`), where `ok:false` is
  *true* because the gate did not certify. `affected`/`violations` still ship and the EXIT CODE is unchanged
  (0/1 on the violations actually found — a question this run can still answer). The prose channel carries
  the same limit: the `✓ within policy` all-clear is replaced by a line naming the unanalyzed units, since
  closing the JSON channel and leaving the identical claim standing in the human one closes nothing.
  Alongside it, `whatif` now **fails loud (exit 2) on a report that does not parse**: it reads only the
  call-graph sidecar, so it was answering a pre-edit all-clear over a report nothing had opened.

- **⟨0.24⟩ `policyVocabulary.aliases` IS AN OBJECT `{alias: [classes…]}`, NOT AN ARRAY OF NAMES**
  (SPEC §3.1, candor-spec `7f5b5ba`). This engine shipped `["corp"]`; candor-ts shipped
  `{"corp": ["reflect"]}` and won the shape argument against three engines by quoting §3.1's own reasoning
  back at it, not on a headcount. §3.1 rejects `configSources: [path]` because *a disclosure that names the
  source but not the content leaves the reader knowing they were affected and not how* — and
  `aliases: ["corp"]` fails that test one level down. **`corp = reflect` and `corp = reflect,native` gate
  DIFFERENTLY under one unchanged policy line**, and under the array both runs disclosed the byte-identical
  `["corp"]`: the alias NAME is precisely the part that did not change, so it cannot be the part that tells
  the reader which gate ran. The object is a strict superset (`Object.keys` recovers the array). Class
  tokens are sorted, so declaration order cannot change the bytes; `config` keeps its position — the content
  is disclosed in addition to the source, never instead of it.

- **⟨0.24⟩ `errors[].kind` NORMALISED ONTO THE CLOSED FIVE — `forbid form`/`allow values` → `rule-form`**
  (SPEC §3.1, candor-spec `f735b16`). The pinned set gained a fifth member, `rule-form`, because it had been
  closed over its author's sample rather than over the domain: this engine emitted two rows for a rule whose
  KIND is recognised (`forbid`, `allow`) but whose FORM is malformed, and none of the four values described
  them. Reporting them under their own spellings rather than folding them into `rule-kind` was the right
  call — `rule-kind` on `forbid glued->arrow` tells a consumer that `forbid` is not a known rule kind, which
  is false — but the spellings were unhyphenated and outside the set, so no consumer could compare them with
  another engine's answer. **The hyphen is not decoration**: it is what makes the value machine-comparable.
  `rule-form` did NOT swallow `rule-kind` — `frobid a -> b` names no rule at all and still reports
  `rule-kind`, because respelling the head token and fixing the line's shape are different remedies. (The
  three space-spelled values `effect name` / `allow effect` / `rule kind` were normalised at `74fd040`;
  these two were the remainder.)

- **⚠ ⟨0.24⟩ PRECEDENCE BINDS THE VERDICT, NOT THE POLICY GATE — a certain BASELINE regression was deleted
  from the machine channel by an unrelated policy refusal** (SPEC §3.1, candor-spec `4c79958`). Measured, a
  pure function gaining an `Fs` call against a frozen baseline: `CANDOR_BASELINE=b --gate-json g` → exit 1
  with `violations: ["AS-EFF-005"]`; add `--policy P` carrying a bad class token → **exit 2 and no
  `violations` key at all**. The `[AS-EFF-005]` line still printed on stderr, so the human kept the
  regression and CI lost it — a typo in a policy token downgraded "your change added an effect" to "could
  not evaluate". The AS-EFF-005 ratchet is a violation PRODUCER that runs before the policy gate by design
  and records into the same verdict; the earlier precedence repair was scoped to the policy gate's own
  list. The refusal is now weighed by the caller, and the arm is keyed on *"this run evaluated nothing"*,
  never on *"this run ended refused"*. **Verdict-affecting**: such a run now exits **1**, not 2, and the
  document carries the violation PLUS `refused`/`reason`/`unevaluated` (every rule of the refused policy,
  not only the offending one). A refusal with nothing standing above it is unchanged: exit 2,
  `refused: true`, no `violations` key.

- **⟨0.24⟩ THE STALE-DOCUMENT RULE, OVER ITS CONDITION RATHER THAN ITS EXIT SITES** (SPEC §3.1,
  `1503368` + `901f14d`). Found while checking the mirror of the fix above. `1503368` made a refusal write
  its document and `901f14d` generalised that over machine output paths — both implemented at the exit
  sites that had been measured. On a `--gate-json` path a clean run had left `ok: true`: a baseline with no
  provenance header → **exit 2, the path still reads `ok: true`**; an unreadable scan target → **exit 2,
  the path still reads `ok: true`**. Two unrelated causes, one stale green, and a CI wrapper reading that
  path unconditionally passes. Threading the sink into each of the ~20 `System.exit(2)` sites is the fix
  scoped to the POSITION and still misses every site nobody enumerated (a crash, an OOM, a kill), so the
  path is now **armed fail-closed when the flag is PARSED** — `ok:false, refused:true` with a reason saying
  the run never completed — and every normal path overwrites it, leaving a completed run's bytes unchanged.
  `-` (stdout) is excluded: that stream carries exactly one document, and its own test pins that.

- **⚠ ⟨0.24⟩ THE POLICY-VOCABULARY ANCHOR KEYED ON THE `--policy` FLAG, so `CANDOR_POLICY` gate-PASSED
  silently** (SPEC §3.1, candor-spec `99eb4e9`). `unknown-alias` resolves relative to the policy file's
  directory — but this engine tested `policyArg != null`, so a policy supplied through `CANDOR_POLICY` (CI's
  primary channel) or the config `policy` key fell back to the TARGET's config and expanded its aliases
  there. Measured, one policy and one target, the target defining `corp = native` and the policy's config
  `corp = reflect`, over a reflect-caused `Unknown`: `--policy <file>` → exit 1, `gate --report` → exit 1,
  **`CANDOR_POLICY=<file>` → exit 0, `ok: true`**. The anchor is now the RESOLVED policy path however it was
  supplied, resolved once so the anchor and the gate cannot disagree. Target-scoped keys (`net-partner`,
  `deps`) still anchor at the target, and that half has its own test.

- **⟨0.24⟩ `unevaluated` was a KIND AGGREGATE and lost WHICH rules** (SPEC §3.1, candor-spec `fc4b5f6`;
  candor-ts is the reference shape). `gate --report` emitted `{"rule": "forbid (× 2)"}` for two distinct
  `forbid` lines and `{"rule": "allow Fs/Net"}` for every `allow` — answering *how many* where the operator
  asked *which*, so a consumer could not tell which of their boundaries went unchecked. Now one entry per
  rule with the RAW policy line verbatim, and each `why` about its own rule. `PolicyRule.Forbid` gained the
  `src` field its `Deny`/`Allow` siblings already carried.

- **⚠ ⟨0.24⟩ A TYPO'D EFFECT NAME DELETED THE RULE SILENTLY** (SPEC §6.2, candor-spec `1e1748a`). Measured:
  `deny Nett app` → exit **0**, `allow Nett host.example` → exit **0** — the operator reads an armed gate
  that does not exist. Both are now policy errors (exit 2): `allow`'s effect position is a fixed, closed
  set with no scope reading available in it, and a `deny` whose effect list is EMPTY after scope-splitting
  is malformed under either reading. **The genuinely ambiguous middle stays permissive by design** —
  `deny Net Exex app` still parses with `Exex` as the scope, with its own control test — and form failures
  (a value-less `allow`, a malformed `forbid`) stay dropped-and-reported. **Verdict-affecting**: a policy
  carrying either typo now refuses instead of running gateless.

- **⟨0.24⟩ `errors[].accepted` + the closed `kind` set pinned** (SPEC §3.1, candor-spec `901f14d`).
  `accepted` was already an array of tokens here and the field names were already the pinned ones; both are
  now held by a test rather than by luck. `rule kind` → `rule-kind` and `effect name`/`allow effect` →
  `effect-name`, completing the closed set. **Reported, not papered over**: two rows report a FORM failure
  (malformed `forbid`, value-less `allow`) and the closed set has no member for them; they are deliberately
  NOT mapped into `rule-kind`, since `accepted: ["<scope> -> <scope>"]` there would tell a consumer that
  `forbid` is not a known rule kind, which is false.

- **⟨0.24⟩ THE MCP SERVER ANSWERED FROM THE PREVIOUS RUN'S REPORT AFTER A SCAN THAT FAILED** (SPEC §3.1's
  stale-document rule, `1503368` generalised over output paths by `901f14d`). `ensure_report()` discarded
  the scan's result and returned `os.path.exists(REPORT)`. Measured: a good jar scanned, the same path then
  replaced by a corrupt one; the scan exits 2, and `candor_effects` kept returning the old jar's
  `Net`/`hosts`/`netClass` for bytecode that was no longer there. The check is now on the invariant (the
  report must be at least as new as the newest class) rather than on the exit code — exit 1 is a gate
  VIOLATION and writes a perfectly good report. `isError` is set on exit ≥ 2 only. candor-java ships no LSP
  surface, and its MCP has no `candor_gate` tool; every tool shells out to the real CLI, so there is no
  second evaluator to skip a withhold path.

- **⟨0.24⟩ `parsepolicy` MUST NOT REFUSE — implementing the class-token rung in the PARSER took the whole
  four-way differential offline** (SPEC §3.1, candor-spec `6929dce`). The refusal below was right for the
  gate and wrong here: this engine put it in `parsePolicy`, so `parsepolicy` exited 2 with **empty stdout**
  on the conformance battery — which carries such tokens deliberately — and the suite **HALTED at PART 4**
  ("FAIL: candor-java parsepolicy errored on the battery"). candor-ts did the same; rust and swift did not.

  The refusal belongs to the gate, which must not enforce a policy it cannot honour as written. It does not
  belong to the witness, whose job is to answer *what did this engine make of my policy?* — most valuable
  exactly when the answer is "not what you meant". So `parsepolicy` now emits its parse **plus an `errors`
  list** naming each unrecognised token, its `kind`, the `accepted` set, and the rule it appeared in, and
  **exits 0** (stderr additionally says the gate will still refuse, so the 0 is not read as a green light).
  The token APPEARS there rather than being dropped: a diff that cannot tell "dropped" (pre-⟨0.24⟩) from
  "rejected" cannot pin this rung. The key is omitted when empty, so a clean dump is byte-identical.

  **The gate is unchanged and that is the risk this carries**, since moving a refusal out of a parser is
  exactly the edit that re-opens the fail-open. Verified after: `gate --report`, `scan --policy`, `whatif`,
  `fix`, `fix-gate` and `unverified` all still exit 2 on `deny Unknown[dispatch,nativ]` and
  `deny Net[known-partner,unkown-host]`, naming the token and the accepted set. An unreadable policy FILE
  still exits 2 from `parsepolicy` too — there is no parse to report. The pair (witness 0, gate 2 on the
  same file) is one test, with a mutation control on each half. 604 tests pass; PART 4 now MATCHes four-way.

- **⚠ ⟨0.24⟩ A certain violation now DOMINATES a refusal — a refusal standing beside a firing rule was
  deleting the violation from the verdict document** (SPEC §3.1). Three outcomes can be live at once and
  the order is **violation (1) > refusal (2) > incomplete (2)**, forced by Lemma 2 rather than chosen: a
  rule that FIRES on evidence the report carries rejects the policy, and `Reject` being upward-closed, no
  resolution of the unanswerable rule could un-reject it. Measured here on a report with one `Fs` unit and
  one inherited reasonless `Unknown`: `deny Fs app` alone gave exit 1 with a document naming the violation;
  `deny Fs app` **plus** `deny Unknown[dispatch] app` gave **exit 2 and no document at all**. Four-way
  agreement, and four-way wrong.

  Rules that cannot be evaluated are now WITHHELD per (rule, function) rather than short-circuiting the
  run, and disclosed on stderr AND in the verdict document under a new **`unevaluated`** key (omitted when
  empty, so every other verdict is byte-identical). The withholding is load-bearing, not tidy:
  `reasonClassesOf` floors an empty class set at `unresolved`, so once the refusal stopped short-circuiting,
  `deny Unknown[unresolved]` over an inherited reasonless `Unknown` began emitting a violation record for a
  class the report never asserted — a fabrication reachable only through this change, and closed by §3.1's
  own minimal-refusal rule. Three rows in `GateReportVerbTest` flip to exit 1, all correctly.

- **⚠ ⟨0.24⟩ A REFUSAL now writes its `--gate-json` document — it used to write nothing, so CI re-read the
  PREVIOUS run's verdict as current** (SPEC §3.1). Measured with a green verdict already at the path: all
  six refusal routes (unanswerable scoped `deny`, `forbid`, `allow`, unreadable policy, unreadable report,
  and the SCAN route's unreadable policy) exited 2 leaving the file untouched. A green file from
  yesterday's clean run is how a refusal becomes an all-clear; deleting the path is not the fix either,
  since a consumer treating a missing file as "nothing to report" fails open by another route.

  The document is fail-closed to a NAIVE reader — `"ok": false` plus `"refused": true` and the reason —
  and it carries **no `violations` key at all**, not an empty array: the gate is making no claim about
  violations, and `[]` is precisely the claim it cannot make. A usage error still writes nothing (the
  command was never a gate invocation).

- **⚠ ⟨0.24⟩ An unrecognised reason-class or Net destination-class token in a policy is now a POLICY ERROR
  (exit 2), not a warning-and-rewrite** (SPEC §6.2). The clause used to justify drop-with-warning on the
  policy side by asserting a dropped token can only WIDEN the rule. Measured, it does both:
  `deny Unknown[corp]` widened to a bare `deny Unknown` **while printing "ignoring policy rule"** — a false
  disclosure — and `deny Unknown[dispatch,nativ]`, a typo BESIDE valid tokens, silently NARROWED to
  `[dispatch]` and stopped gating native-caused holes while the gate still looked armed. That half is
  **fail-open** and it is the common case. End to end, `gate --report` gave **exit 0** on the narrowing
  form and exit 1 on the widening one — two wrong answers from two rewrites of the same one-line policy.

  Both class vocabularies take the rule (the ruling names the reason class; the Net destination class was
  measured to have the identical defect). The diagnostic names the token, lists the accepted set and points
  at `unknown-alias`, from one `Policy.policyFailure` shared by every GATE call site. (`parsepolicy` shares
  the wording but not the posture — see the §3.1 entry above.)

- **⚠ ⟨0.24⟩ POLICY VOCABULARY now anchors at the `--policy` file's directory on BOTH routes — a third file
  could otherwise flip the verdict** (SPEC §3.1). The gate verbs anchored `.candor/config` discovery at the
  policy file while the scan route anchored at the target, so with the policy filed outside the scan tree
  the same rule expanded differently. Measured with `unknown-alias corp = native` beside the policy and
  none beside the target: `scan --policy P` **exit 1** (alias unresolved → rule widened to bare
  `deny Unknown`) vs `gate --report R --policy P` **exit 0** (alias resolved → no match). §3.1's
  byte-equality MUST broken by a file that is neither the report nor the policy; now 0 and 0.

  Target-scoped keys (`deps`, `net-partner`, scan settings) keep anchoring at the target. **`whatif` and
  `fix-gate` never loaded `unknown-alias` at all** and now do, so the pre-edit verbs and the gate cannot
  read the same rule two ways. And the ambience is DISCLOSED: the verdict document carries
  **`policyVocabulary: {config, aliases}`** naming the file whenever a rule referenced a config-supplied
  alias — on a reference, not only on a firing, because the measured harm was a GREEN verdict a vocabulary
  file made green. Omitted when unused.

- **⟨0.24⟩ The `scan --policy` ≡ `gate --report` equivalence test is now a real BYTE comparison.** It
  compared only the violation count and the exit code, which is the weakest reading of a MUST that names
  `analyzed.count`, `reasonClass`, `netClass` and the coverage advisory — and this is the reference engine,
  so those fields were pinned by the newer engines' suites rather than by java's own. Both documents are
  now compared as bytes over 12 policies, with a mutation control inside the test, non-vacuity assertions
  (≥ 4 failing policies; `reasonClass` and `netClass` present in the compared bytes), and verification
  against a real injected drift that the old test passed cleanly. Confirmed byte-equal on a 1432-function
  corpus (candor-java's own fat jar) across 6 policies.

- **⚠ ⟨0.24⟩ A chained dep report with `analyzed.count: 0` no longer buys COVERAGE — "I judged nothing"
  must not read as full coverage** (SPEC §2). A report carrying `functions: []` and `analyzed.count: 0`
  was strictly MORE confident than not chaining the package at all: its caller dropped out of `functions`
  entirely, which under ⟨0.21⟩ is a positive purity claim, with no `invisible`, no `coverage.uncovered`
  and no line on stderr — while the same scan with `CANDOR_DEPS` unset disclosed both. Measured here on a
  two-caller fixture: report entries **2 → 0**, `coverage` **present → absent**, and `deny Fs` **exit 1
  (trusted) → exit 0**. A silent under-report, found four-way by conformance PART 26.

  **The rule lives in `Loader.loadCrossDeps`, beside the §2.1 staleness and ⟨0.21⟩ incompleteness gates**,
  as a third conjunct on the `depCoveredPkgs` registration — the κ-ledger's "whose silence do we trust"
  set, and the one place coverage is granted. It is not in the gate: a gate reads its verdict off a
  coverage decision already made, so putting it there would mean repeating it per verb.

  **The second row is the control, and it is why this is not a one-liner.** `functions: []` is equally the
  shape of an all-pure dependency, whose empty report SPEC §2 chaining rule 3 requires a consumer to
  BELIEVE. Only ⟨0.21⟩'s `analyzed.count` tells the two apart, so the predicate is keyed on that integer
  and never on the emptiness of `functions`; a count > 0 report is untouched, unhedged, still exit 0.
  Blast radius measured over **1997 JVM dependency jars** (deduplicated `~/.m2`): 79 (4.0%) emit
  `count: 0`, of which only **6** actually granted coverage — the other 73 carry no `packages` at all
  (POM-aggregator starters, native-binary and webjar artifacts) — while **104** reports are the legitimate
  all-pure kind and every one of those carries packages. A fix keyed on emptiness would have withdrawn 104
  real claims to catch 6.

  What is withheld is the report's SILENCE, never its entries: a count-0 report has none to withhold, and
  the strictly-additive posture is asserted on an arm that does. `depChainedPkgs` is deliberately NOT
  gated, for the reason recorded at its own registration. Row 3 of the spec's table is a behaviour
  **change**: a manifest-less empty report (a pre-⟨0.21⟩ producer) now falls back to the unchained reading
  too, since nothing on its wire says whether it judged anything. Rows in `StaleDepTrustTest` (both
  controls plus their divergence, mutation-verified in three directions) and `test/smoke.sh`; PART 26's
  CONTROL SEPARATION for java moves from INDISTINGUISHABLE to **SEPARATED on 56/80 cells**, and its
  `empty_zero` waiver from 72 ABSENT cells down to 16.

- **⟨0.24⟩ `--class` now has a VALUE GRAMMAR, and refuses a filter it cannot honour (exit 2)** (SPEC §6.2).
  `--class <c>[,<c>…]` takes ONE comma-separated list and is **not repeatable**; an **unrecognised token**
  is a usage error naming the token and listing the accepted set. Previously `candor unverified --class
  dyanmic` printed "ignores unknown reason-class" to stderr and **exited 0 with an answer document** —
  and so did a repeated `--class`, which silently meant "the last one".

  **Why exit 2 and not the policy side's drop-with-warning, which is where that behaviour came from.**
  The two invert. On the policy side a dropped token leaves a **wider** rule standing, so the gate can
  only over-fire and the failure is loud. Here it leaves a **narrower filter**, so `--class dyanmic`
  silently answers a question the user did not ask, **with a smaller number** — on the one verb whose job
  is to name the holes a green gate is hiding, where a smaller number is indistinguishable from a real
  all-clear. That is the same fail-open the transitive/fail-closed repair above closes, one exit code
  away. A query flag that cannot be honoured is refused, not approximated.

  Parsed once in the argument loop, so it applies to **every** verb taking `--class` (`unverified`,
  `blindspots`) by construction rather than per call site. `dynamic` and `*` are accepted (the diagnostic
  §6.2 prescribes uses `dynamic`, so it must be); an empty value (`--class ""`, `--class ,`) is refused
  too — it names no class, so it selects nothing, which is the narrowest wrong answer of all. Controls in
  `test/smoke.sh` assert both directions per verb: the typo and the repeat exit 2 and NAME what was
  wrong, and `dynamic`, `*` and a comma list still exit 0, so the refusal has not swallowed the values it
  exists to protect. Conformance PART 27 row R5 `value-grammar`.

- **⚠ ⟨0.24⟩ `unverified --class` resolves the reason class TRANSITIVELY and FAILS CLOSED — it used to
  under-report the holes it exists to surface, and under-report MORE the more you narrowed** (SPEC §6.2).
  The filter tested `unknownWhy`, the DIRECT field, which is the wrong field for this question twice over.
  §4 makes `unknownWhy` direct-only *by design* — a reason names a site in the function's own body — so a
  function whose `Unknown` is purely INHERITED carried no reason of its own and matched **no filter at
  all**; and an entry the filter could not classify was DROPPED by every filter, including one naming its
  own class. Measured on the conformance fixture (7 Unknown-bearing entries, hand-written report):
  `--class unresolved` selected **0, now 3**; `--class dispatch` **1, now 3**; `--class reflect` **1, now
  2**; `--class dynamic` — which aliases every genuine class and must therefore exclude nothing on a
  setup-free report — **2, now 7**.

  **The repair is structural, and that is the point.** `unverified` carried an OPEN-CODED SECOND COPY of a
  classification the gate beside it already did correctly, which is the exact defect §6.2 was written
  about ("two implementations of one rule inside one engine, one of them correct, drifting silently
  because nothing compared them"). There is now one: `Policy.reasonClassesOf` / `Policy.reasonClassMatches`
  over `Policy.gateInputFromReport`, called by BOTH the gate's `Unknown[c…]` scoping and this verb. A
  disclosure that contradicts the gate beside it is worse than either being wrong alone — it says your
  gate is green *and* under-reports why you should not believe it.

  **`blindspots --class` is deliberately NOT changed and shares no part of the fix.** §3.1 makes
  `blindspots` the SOURCE view: a unit whose `Unknown` is purely inherited is *defined out of it*, so
  every entry it filters carries a direct reason by construction and the direct-only read is CORRECT
  there. Resolving transitively would pull in exactly the units the verb exists to exclude, turning a
  ranked worklist of root causes into a list of everything downstream of them. One verb's definition is
  the other verb's bug; a shared code path here would have been a shared defect. Measured unchanged on
  the same fixture (2 sources; `--class dispatch` → 1, `--class reflect` → 1).

  **⚠ The verdict change is on `gate --report`, and it is an equivalence repair.** §6.2 requirement (3)
  says a reasonless `Unknown` CONTRIBUTES `unresolved` — gated on the function having a DIRECT `Unknown`
  IT DID NOT NAME, never on its reason set being absent (absence is also what an INHERITED `Unknown`
  looks like, and marking those is the mirror fabrication). `gateInputFromReport` now applies that per
  ENTRY, before the fixpoint, which is what makes it compose: a caller of one reasonless entry and one
  `dispatch:` entry accumulates `{unresolved, dispatch}` and is caught by BOTH filters — the counter-
  example in which ADDING a call turned a red verdict green. Consequence on a hand-authored or foreign
  report: an entry with `direct: ["Unknown"]` and no `unknownWhy` now makes `deny Unknown[unresolved]`
  FIRE (was exit 2, refused) and `deny Unknown[native]` TOLERATE (was exit 2) — which is what
  `scan --policy` already did over the same signature, so refusing had become a divergence between the
  two routes. The answerability REFUSAL is unchanged for the case it was measured on — an INHERITED
  `Unknown` with no `calls` edge to a reason, where nothing in the report bears on the class — and that
  row is now pinned with a fixture that actually builds one (it said INHERITED in a comment while the
  report it wrote said `direct: ["Unknown"]`).

  Both halves verified BY MUTATION: contributing `unresolved` unconditionally turns exactly the two
  mirror-fabrication controls red (an inherited-but-classified caller, and the caller of a reasoned
  source) plus both gate refusal rows; dropping the fixpoint turns exactly the four transitive rows red.
  Note that `--class dynamic` alone survives BOTH mutations — a repair that merely made it converge, by
  keeping everything, would look done — which is why the discrimination control is not optional.
  Regressions: `test/smoke.sh` "== --class reason-class filter (§6.2) ==" (driven through the shipped
  launcher and PARSED — the contract here is an exit code and a JSON document, and a unit test can agree
  with a binary that prints something else),
  `GateReportVerbTest.aReasonlessDirectUnknownContributesUnresolvedRatherThanBeingRefused`, and
  conformance PART 27 rows R1 / R5.

- **⟨0.24⟩ `ambiguous:` is now the FIFTH canonical §4 `unknownWhy` kind, and candor-java recognizes it as
  one** — the analyser's own NAME RESOLUTION was ambiguous (two same-named local definitions), so no owner
  could be formed at all. It is not a `dispatch:` with a missing body (there an owner type *was* formed, and
  the detail is the normative `owner.member`) and not a `callback:` (no function value is involved).
  **No verdict changes**: §6.2 has always projected `ambiguous:*` to class `dispatch`, and this engine's
  gate has always classified it through the string path, so a CONSUMER was already correct — which is
  exactly why nobody noticed the vocabulary it drew from did not contain the kind. What was non-conforming
  was the *typed* half: `UnknownReason.Kind` listed only the old canonical four plus java's two migration
  kinds, so `ambiguous:` read as a foreign prefix, `kind()` was `null`, and `ReasonClass.of` handed back
  `unresolved` where §6.2 says `dispatch`. `AMBIGUOUS` is now a first-class `Kind`, not a tolerated
  exception, and explicitly NOT a migration kind — migration kinds are the ones being reconciled away
  (java's own `task-handoff:`/`indy:`); this one is permanent. `dep:`/`dep-stale:`, which §4 ⟨0.24⟩ now
  REGISTERS, are promoted the same way: `Kind` members with an explicit `classify` branch pinning them to
  `unresolved`, rather than reaching that class by falling through the catch-all.

  candor-java **emits none of the five's `ambiguous:`** — a JVM invoke carries owner+name+descriptor, so
  bytecode name resolution is never ambiguous — but it **consumes** them: a chained dependency's report
  contributes its reasons into this scan (`depTransitiveWhy`), so a candor-rust `ambiguous:` both gates
  here and is relayed into this engine's own `unknownWhy`.

  The control is pinned in both directions: an off-vocabulary `banana:whatever` is still foreign — no
  `Kind`, and the conservative `unresolved` catch-all under §2 forward compatibility — asserted through
  the model *and* end-to-end through `gate --report`, so "learned a fifth kind" cannot be confused with
  "stopped classifying kinds". Regressions: `ReasonClassTest.theFiveCanonicalKindsAndTheTwoRegisteredOnesAreRecognized`,
  `ReasonClassTest.anOffVocabularyKindIsStillForeign`,
  `GateReportVerbTest.anOffVocabularyKindStillClassifiesUnresolvedNotAsTheNewCanonicalOne`.

- **✨ ⟨0.24⟩ `gate --report <locator> --policy <file>` — apply a policy to an EXISTING report, with no
  scan** (SPEC §3.1). Exit codes and `--gate-json` verdict are exactly `candor <classes> --policy <file>`'s;
  the only difference is that `S` and `D` are READ from the report rather than recomputed from bytecode.
  `--json` is `--gate-json -`. Two things this buys, and the second is why the spec makes it a MUST.

  *The supply-chain verb.* Gating a dependency's published report is what an adopter actually wants and
  could not previously express without re-analysing code they do not have.

  *It makes the gate reachable as a function of a GIVEN signature.* `scan --policy` recomputes the effect
  set from source, so the classifier is always in the loop; `whatif` reports only what a hypothetical
  INTRODUCES (a report already carrying `Net` under `deny Net` answers `ok: true`, by design). So a defect
  in the GATE and a defect in the CLASSIFIER were indistinguishable from any test that could be written.

  **The seam.** `Policy.checkPolicy` split into `gateInputFromScan` (the fixpoints that used to sit inline)
  and `Policy.gate(GateInput)` — the only §6.2 matching code in the engine. The report route
  (`gateInputFromReport`) builds the same record from a written report. There is deliberately no second
  copy of the matching: §6.2's ⟨0.24⟩ clause exists because an open-coded copy drifted from the gate
  silently, "because nothing compared them".

  **It reads the report file and NOTHING else** — no `.callgraph.json`, no chained dep, no `.hierarchy.json`,
  no re-classification of hosts/literals through this machine's config. An entry the report OMITS is pure
  (the ⟨0.21⟩ claim), and the test that proves it puts a sidecar naming the absent function AND a chained-dep
  report supplying it AND a `.candor/config` wiring that dep into the one directory the verb does open —
  with the positive control beside it, since a verdict that never fires would pass the negative half alone.
  Verified by mutation: back-filling from the sidecar fails both halves.

  **A rule whose evidence the wire does not carry is REFUSED (exit 2), naming it — never approximated.**
  Approximating always fails OPEN here, and a gate that passes for lack of evidence is the failure the gate
  exists to prevent. Three cases, each measured:
  - `forbid A -> B` needs the full call graph, and a report's `calls` is effect-relevant, so a crossing into
    a wholly PURE unit is invisible in it.
  - `allow <E>` needs the AS-EFF-008 surface-completeness marker, which rides the wire for no effect at all.
    `netClass: unknown-host` LOOKS like it for `Net` and is a different predicate (`netDestClass` returns it
    for any unrecognised host, so a fully-visible `api.stripe.com` carries it). The first cut of this verb
    did reconstruct it that way and the scan-vs-gate equivalence test refuted it in one run: 2 functions
    flagged that the scan passes.
  - ⚠ **A CLASS-SCOPED `deny` over an entry whose evidence is absent.** `deny Net[unknown-host]` reads
    `netClass`; `deny Unknown[dispatch]` reads a reason class resolved transitively over `calls`. Both are
    OPTIONAL wire fields. When absent, the matcher sees an empty set, nothing matches, and the effect is
    **dropped from the violation** — the narrowing succeeds precisely BECAUSE the evidence is missing.
    MEASURED, one function per row: a `Net` entry with no `netClass` gave `deny Net[unknown-host]` **exit 0**
    while bare `deny Net` gave exit 1; an inherited `Unknown` with no `calls` gave `deny Unknown[dispatch]`
    **exit 0** while bare `deny Unknown` gave exit 1. An absence-keyed relaxation of a fail-closed gate,
    inside the newest verb — the exact class ⟨0.24⟩ exists to remove. Now exit 2. Refusing costs nothing on
    a report this engine wrote: `netClass` is emitted for every `Net`-bearing entry and is never empty (the
    derivation floors it at `unknown-host`), and an inherited `Unknown` always has its callee in `calls`
    (the callee carries `Unknown`, so it is effectful). The check is per (rule, function), so a scoped rule
    whose own matches carry their evidence still evaluates.

  Each refusal names exactly what a future format rung must add.

  **Equivalence, measured.** On candor's own 970-function report across 13 policies (6 failing, up to 113
  violations), and on a second fixture built to make the scoped arms non-vacuous across 12 more
  (`Net[unknown-host]` 3, `Net[known-telemetry]` 2, `Unknown[reflect]` 2, `Unknown[dispatch]` 0 —
  discriminating, not blanket), the two routes produce **byte-identical `--gate-json` verdict documents**,
  including `analyzed.count`, `reasonClass`, `netClass` and the coverage advisory. The spec's "a consumer
  must not be able to tell the two apart from the output alone" holds literally, on all 25 rows.

  **Differential against the reference model** (`candor-spec/reference/policy_model.py`), 256 signatures ×
  7 verbs = 1792 rows: `deny Fs`, `deny Fs Unknown[reflect,unresolved]`, `deny Exec Unknown[native]` and
  `pure` agree **exactly** (0 disagreements over 256 points each). Every one of the 100 remaining
  disagreements is a single family — a signature containing `Db`, under a `deny Net` — where the model
  applies PAPER3 Definition 4's refinement preorder (`Db ⊑ₑ Net`) and the engine intersects the denied set
  with `inferred`. Direction is uniform: model REJECT, engine pass. SPEC §6.2's normative `deny` grammar
  has no refinement clause, so this is a MODEL-vs-CONTRACT divergence rather than an engine defect;
  reported upstream, and pinned in both directions here rather than patched, since making `deny Net` fire
  on `Db` would silently tighten every existing policy in the family.
- **⟨0.24⟩ The report-locator globs exclude ALL of §2.2's reserved sidecar segments, from ONE list**
  (`Loader.isSidecarName`, `Query`). This engine carved out `.callgraph.json` and `.hierarchy.json`;
  candor-ts carved out six; the spec now enumerates seven family-wide (`callgraph`, `hierarchy`,
  `calibrated`, `layerreach`, `locs`, `gate`, and the `encountered-*` family) precisely because the engines
  were drifting and nothing said they should not. Cross-engine reading is not hypothetical — the
  conformance frontier differential has one engine produce and another consume — so the drift was a live
  loss, not a spurious warning. MEASURED on a directory holding one real report and two foreign sidecars:
  `candor map` disclosed *"locator … matches 3 reports; using report.asm.gate.json"* — a false ambiguity —
  then picked the sidecar (`gate` sorts before `jvm`, and the resolver takes the lexicographically first
  hit) and REFUSED every query with *"not a candor report: object has no 'functions' array"*, about a file
  the user never named, while the report it wanted sat beside it. Exit 2 and no answer over intact data.
  The reference engine's other two consequences do NOT apply here: this engine reads provenance from the
  report it resolved rather than from the first file by sorted path, and it has no `reports` verb to
  mislist. It stays a DENYLIST over the reserved segment — the inversion (accept only known backends) is an
  allowlist, and a report whose type segment nobody anticipated would become silently invisible to every
  query, a false all-clear; a denylist can only be incomplete, and incompleteness here is loud. The word is
  reserved in the sidecar SEGMENT POSITION, not banned from the name: `report.hierarchy.jvm.json` — a
  package legitimately named `hierarchy` — still resolves, and that control is pinned. Segment COUNT is
  explicitly not the discriminator (it would exclude this engine's own 3-segment sidecars and not a
  2-segment one from another producer); a stale comment claiming it was has been corrected. Both globs plus
  the CANDOR_DEPS directory walk now ask the one predicate, so no two lists can drift apart again.
- **⚠ ⟨0.24⟩ A reasonless `Unknown` CONTRIBUTES `unresolved` to a function's reason-class set — and the
  contribution is made where the `Unknown` is CREATED, not where the gate matches** (`Loader`, `DepFn`,
  `Policy`). The old §6.2 rule keyed on ABSENCE: an empty class set was read as `{unresolved}`. Absence is
  not upward-closed, so acquiring a second, classifiable reason REMOVED the default — and under
  `deny E Unknown[unresolved]` a function calling one reasonless dependency was rejected, a function
  calling one reasoned dependency correctly was not, and **a function calling BOTH was not**. Adding a call
  turned a red verdict green: the silent relaxation `reference/policy_model.py` Lemma 2 forbids. No
  rewriting of the emptiness test could have separated those last two — their class sets were identical, so
  the missing information was not in the class set at all. Reproduced on this engine before it was changed.
  Every in-scan site already records an `unknownWhy` beside the `Unknown` it raises, so the one route that
  reached the state was the DEPENDENCY boundary: a §2.1 distrusted report (effects downgraded to `Unknown`,
  its `fn`/`calls`/`unknownWhy` never even parsed) and any entry whose `Unknown` neither its own tags nor
  its published `calls` chain accounts for. Those entries now carry a synthesized reason of their own —
  `dep:<hash>`, or `dep-stale:<pkg>` for the distrusted producer — recorded per dependency ENTRY at load,
  both projecting to `unresolved` (§6.2's conservative catch-all). Because the reason rides the entry rather
  than the consuming function, a caller of a reasonless entry and a reasoned one accumulates
  `{unresolved, reflect}` with no join-time special case, and the reason travels on to anyone who chains
  THIS report. candor-swift reached the same shape independently; SPEC §6.2 ⟨0.24⟩ now names it normative.
  **Verdict impact, measured, because it is the adoption cost.** With TRUSTED dep reports nothing moves:
  0 class sets changed and 0 verdicts flipped on both measured targets. Under a §2.1 STALE report the new
  rule matches a strict superset — on candor-java's own tree (asm+gson chained, staled) 130 of 145
  `Unknown`-bearing functions' class sets changed and **52 flipped `deny E Unknown[unresolved]` from pass to
  reject**; on asm-commons (asm+asm-tree chained, staled) 311 of 311 changed and 2 flipped. Those flips are
  the counterexample row: a function that already carried a classified reason and ALSO reached an
  unaccounted-for `Unknown`. The condition is what makes this a fix and not a flood — contributing on the
  presence of an `Unknown` rather than on the absence of an accounting flips 96 of 141 and 211 of 211 on the
  same two targets with FRESH reports, where the correct rule flips none. Both directions are pinned
  (`ReasonlessUnknownContributesTest`), including a fresh-dep arm whose `Unknown` the dependency's report
  explains — through its own tag and through a `calls` edge — and which must NOT be marked.
- **⟨0.24⟩ The frontier's `viaDispatchOn` join sorts by UNICODE CODE POINT, not by UTF-16 code unit**
  (`Query`). One function carrying several `dispatch:` reasons gets one entry whose `viaDispatchOn` is the
  sorted, deduplicated, comma-joined union of the dispatched members and the raw dot-free details — and the
  spec pins the collation, because the natural implementation differs per language and two engines must not
  drift on a field neither of them re-parses. Rust's `BTreeSet<&str>` gives code-point order for free;
  java's `TreeSet` used NATURAL String ordering, which is `String.compareTo` — UTF-16 code unit — agreeing
  on ASCII and disagreeing above the BMP, where a supplementary character sorts as if it were below every
  BMP character from `U+E000` up. Reachable rather than theoretical: the dotted form is `<owner>.<member>`
  built from user identifiers, and all four analysed languages permit non-ASCII ones. Now an explicit
  code-point comparator. Deliberately NOT `getBytes(UTF_8)` compared unsigned, which is the shorter spelling
  of the same order but is lossy on an unpaired surrogate (all of them encode to `?`) — a `TreeSet` reads
  `compare == 0` as a duplicate, so two distinct details would silently collapse to one, reintroducing the
  drop class this rung exists to close. Both hazards pinned: the ordering test uses `U+1D400` against
  `U+FB00` (the two orders disagree, so it fails under natural ordering) and the collapse test fails under
  the byte comparator. All-ASCII output is byte-identical.
- **⟨0.24⟩ A DOT-FREE `dispatch:` detail is DISCLOSED on the `callers --include-unknown` frontier, not
  dropped** (`Query`). A detail with no dot (candor-rust emits `dispatch:untyped cross-package receiver`
  when no owner type could be formed at all) names no `OWNER` and no `M`, so condition (3) — "is a
  confirmed reacher an override of `OWNER.M`?" — is UNANSWERABLE. `simpleMethod`/`declaringType` both fall
  back to the whole string when there is no dot, so the lookup missed and the entry vanished. MEASURED on
  a report carrying one dotted and one dot-free source: the frontier listed only the dotted one, in BOTH
  the hierarchy and the no-hierarchy arm, with no diagnostic naming the dropped one. An unanswerable
  condition must not be scored as a failed one — the entry is now listed with `viaDispatchOn` set to the
  RAW DETAIL verbatim, the same direction the no-hierarchy fallback already takes one rung up. Detected
  structurally (no dot before any descriptor), not by matching a known wording: an allowlist of strings
  would silently drop every wording it did not enumerate, which is the defect itself. The frontier
  over-lists by construction and asserts nothing into `transitive`, so a spurious entry costs precision
  while a dropped one is a false all-clear on the query.
- **⟨0.7⟩ An EMPTY hierarchy sidecar is now the same input as an ABSENT one** (`Query`). The guard was
  `hier == null`, so a sidecar that exists and parses to `{}` was honoured as a real hierarchy:
  `isSubtypeOf` then failed for every type, condition (3) failed for every dotted source, and the whole
  frontier collapsed to `[]`. MEASURED on the same report: sidecar absent → one entry disclosed, sidecar
  `{}` → nothing disclosed at all. `{}` is not the claim "no type has a supertype" — it is the hierarchy
  pass finding nothing, not running, or writing a stub — so scoring condition (3) as failed on it turns a
  disclosed over-list into a silent empty answer a consumer reads as "no function may reach the target
  through an unresolved dispatch". candor-rust (`has_hier`) and candor-ts (`hasHier`) already treated empty
  as absent; java now agrees. Both rungs pinned by `QueryIncludeUnknownTest`, with controls: a dotted
  dispatch that genuinely fails the subtype test, and a function carrying no dispatch reason, must both
  still be OUT.
- **⚠ ⟨0.7⟩ The type-hierarchy sidecar records WHICH supertype is the superclass** (`ReportWriter`,
  `Loader`, `Cha`, `Query`). `writeHierarchy` wrote a sorted set and threw the kinds away, so a chain lying
  ENTIRELY inside a chained dependency stayed depth-ordered at the consumer and the JLS 15.12.2.5 / 8.4.8
  rule `9f8e71c` implemented — a concrete method inherited from a superclass beats an interface `default`
  at any depth — could not be applied to it. A dep interface `default` therefore shadowed a dep superclass
  body two hops up: both halves of the honesty invariant at once, the real effect dropped AND the
  interface's charged in its place. The sidecar now also carries `"@superclass"`, a sibling key holding a
  FLAT `[type, superclass, …]` array; its PRESENCE is what tells a consumer the kinds are known, and a
  sidecar without it keeps exactly the depth-ordered answer that shipped rather than a guess — reading an
  unmarked list as all-interfaces would push a real superclass below an interface and manufacture the very
  under-report the ordering exists to close. No version gate on either side. ⚠ a chained consumer may newly report the
  superclass body's effects instead of an interface default's — an effect can APPEAR (the under-report) and
  one can DISAPPEAR (the fabrication that replaced it). Measured on 7 chained real jar pairs: 125 of 2 702
  dependency-hierarchy resolution orders change (4.6%; logback-classic 65, httpclient 23, httpclient5 21,
  spring-beans 16) and 2 214 dep types load with a known split — with **0 report changes**: 0 gains, 0
  losses, identical entry and Unknown counts, every dep report byte-identical apart from its build id. The
  fixture is the evidence and the corpus is the fabrication control. `Query.loadHierarchy` was the SECOND
  reader of this file and did NOT skip non-array values — it threw, swallowed it into `return null`, and
  discarded the whole hierarchy, dropping the dispatch frontier to a simple-name match. Fixed with it.
- **⚠ The sidecar's compatibility rule is now a WRITER constraint: every value in it is an ARRAY of
  strings, metadata lives under a `@`-prefixed key, and a metadata key is never the file's only key**
  (`ReportWriter`, `Loader`, `Query`; SPEC §2.2 restated with it). The rung above shipped `"@superclass"`
  as an OBJECT on a reader-side argument, and that argument was false of TWO of the sidecar's three
  readers. The third is in another language and had not been looked for: candor-rust's
  `candor-query::load_hierarchy` deserializes the whole file as `BTreeMap<String, Vec<String>>` in one
  typed call and DROPS IT ENTIRELY when that fails — a strictly typed reader cannot skip anything, and
  `--report <a java report>.json` is a supported route into it. Measured on 7 chained real jar pairs: **0
  of 18 sidecars parsed there** before, **18 of 18** now (3 553 type keys), and over 28 real
  `callers --include-unknown` targets the disclosed frontier falls **1 086 → 983** as the precise subtype
  test comes back. Both marker shapes are read, so a 0.23.1-written dep sidecar keeps its split.
  Separately, the key was written UNCONDITIONALLY, so a sidecar that serialized as `{}` became
  `{"@superclass":{}}` — and candor-ts (`Object.keys(h).length > 0`) and candor-rust (`!hier.is_empty()`)
  both take the PRECISE dispatch frontier iff the map is non-empty, so a key carrying nothing flipped them
  off the documented over-listing fallback onto a walk over an empty hierarchy and withdrew a disclosure.
  It is now omitted iff the sidecar names no type — where a consumer reads it exactly zero times — and
  never merely because it holds no pair, which is a fact a consumer needs. 0 gains / 0 losses / identical
  entry and Unknown counts on both A/Bs; the split count (1 128 dep types) is identical under both
  encodings read by one consumer, which is what says the re-encoding is lossless rather than inert.
- **⚠ ⟨0.21⟩ A chained report that DECLARES ITSELF INCOMPLETE no longer grants coverage** (`Loader`).
  SPEC §2 rule 3 turns a report's silence into a purity claim; a report carrying a non-empty `unanalyzed`
  has just said it never read some of its own source, so its silence about that source answers nothing —
  and it was still registering full coverage for its packages. Chaining it was strictly WORSE than not
  chaining it: the dependency's own scan refuses to certify a gate over unanalyzed code (exit 2) and the
  consumer certified one on its behalf. The same door `7e41327` closed for a report failing the §2.1
  version check, with a different key; candor-ts closed it first (`21277eb`) and this is the JVM half.
  The TREATMENT differs from staleness and that difference is the point: a stale report's entries are
  assertions from a build we do not trust and are downgraded to `Unknown`; an incomplete report's entries
  were derived from source it DID read and are kept **unchanged**. Only the silence hedges — strictly
  additive, no effect is ever removed, and the half-1 `Unknown[dispatch:…]` disclosure still fires
  alongside the ledger hedge rather than being replaced by it. An absent or explicitly empty `unanalyzed`
  is a completeness claim; anything else, including a malformed value, fails closed. The reason is
  printed on stderr. ⚠ a chained consumer may newly carry `invisible: [pkg]` where a dependency's report
  is incomplete, and functions that were absent from the report may appear carrying only that hedge;
  regenerate baselines.

- **⚠ A dep report ENTRY's package was parsed out of the method DESCRIPTOR** (`Loader.entryPackage`). The
  entry-level fallback — the only package registration a chained report with no `package`/`packages`
  envelope gets — took the last `/` in the whole hash, and this engine's hash is
  `owner/Class.method(Ljava/lang/String;)V`, so for every method taking or returning a reference type that
  last `/` landed inside the descriptor: `com.example.Svc.save(Ljava.lang`. It could not FABRICATE
  coverage (the bogus name necessarily contains the descriptor's `(`, which no package name can, so it
  matched nothing), but the registration that never happened cost a disclosure: `depChainedPkgs` is
  conjunct 3 of the half-1 unanswerable-key rung, so an INVOKEINTERFACE into a chained dependency whose
  implementation candor cannot name read as a confident purity claim and `deny Fs Unknown[dispatch]` sat
  at exit 0 against a single-tree control that is exit 1 in both arms. The `pkg#qual` (Rust/TS) branch of
  the same two lines was always exact, so this makes one hash form behave like the other rather than
  introducing a policy. ⚠ a chained consumer of a package-field-less report may newly disclose
  `Unknown[dispatch:…]`, and may stop emitting `invisible` for a package that report does cover.

## [0.23.1] — 2026-07-20

A performance + classifier-soundness patch (spec unchanged at **0.23**). The analysis engine loses two
super-linear cliffs (both output-preserving), a model-SDK over-classification is fixed, and a follow-up
review closed a silent under-report that the first cut of that fix had opened.

- **Performance — the analyze pass is no longer super-linear in class count.** `Cha.chaTargets`
  (class-hierarchy dispatch resolution) is a pure function of the fixed post-load hierarchy, but it was
  recomputed from scratch at every call site that dispatches a given method on a given declared type —
  so its cost (CHA fan-out × superchain walk) compounded as both call sites and hierarchy depth grew.
  Memoizing it by `(owner,name,desc)` flattens the curve from ~2.7 ms/class to ~1.0 ms/class: a
  4585-class corpus scans in 4.4s vs 12.5s (**2.85× faster**), with report output verified byte-for-byte
  identical (it is a cache, not a semantic change). Interactive edit-time scans were already fast; this
  is the batch/large-repo lane. Only the `java -jar`/native analyze pass — no gate or report change.
  A follow-up pass on the reporting stage (`Surface.nearestSource` BFS: pre-sort each function's callees
  once instead of at every BFS node; `HashSet` for the visited set) takes the same corpus to 3.3s —
  **3.77× over the original** end-to-end — again byte-for-byte identical.

- **Performance — the propagation fixpoint is no longer O(V²) on deep call chains.** `computeFixpoint`
  re-swept every caller on every pass, so its pass count equalled the longest back-to-front call chain —
  O(V²) on deep whole-program graphs (a controller→service→repo→… layering, or generated code). Replaced
  the sweep with a worklist over a callee→callers reverse index: a function is reprocessed only when a
  callee actually gained an effect. Same monotone least fixpoint → **output byte-for-byte identical**
  (verified across the library corpora and a 4000-deep synthetic chain; `FixpointTest` + full suite green).
  ~1.8× on a 12000-deep chain, growing with depth; shallow corpora unaffected. Mirrors the equivalent
  worklist fix in the Rust engine.

- **⚠ Llm model-SDK precision — a builder/constructor no longer fabricates `Llm`+`Net`, WITHOUT opening an
  under-report.** The ⟨0.13⟩ model-SDK surface fired on *any* call into a curated provider package, which
  over-classified pure construction (`new OpenAiService(...)`, Spring AI's fluent `cc.prompt().user(..)`
  read `['Llm','Net']` though they dispatch no request). A constructor (`<init>`) is now excluded, and the
  Spring AI ChatClient fluent *builders* are carved out by a **denylist** (`SPRING_AI_CHATCLIENT_BUILDERS`)
  layered over the retained `org.springframework.ai.` blanket — so every real dispatch (chat, **streaming
  terminal**, **`EmbeddingModel.call`**, and anything not explicitly listed as a pure builder) still
  classifies `Llm`+`Net`; a builder we forget to list merely over-reports (safe), never silently drops an
  effect. (The first cut narrowed dispatch to an allowlist and silently under-reported streaming/embedding
  calls — caught in review and corrected before release; regression anchors `springAiChatClientStream` +
  `springAiEmbeddingCall` now pin it.) Closes the two `kappa_libs_probe` fabrications
  (`openaiServiceBuilderPure`, `springAiPromptBuilderPure`).

## [0.23.0] — 2026-07-20

Spec floor → **0.23** (the cross-package interface-dispatch rung; report/verdict schema unchanged). This
release folds in a large classifier-soundness wave driven by the *reconcile-against-reality* loop — running
the transitive `candor verify` oracle against Apache commons-`dbcp2`/`compress`/`vfs2` to surface real silent
under-reports on code we did not write, then fixing the classifier — plus a value-provenance precision layer
and an oracle refinement. All changes are soundness-increasing (§4 trust contract) and regression-gated.

- **⚠ super-call through a generic intermediate superclass** now propagates the inherited method's effect
  (was silently dropped — dbcp2 pool-lifecycle `Clock`).
- **⚠ opaque callback → synchronous invoking HOF** (`forEach`/`forEachRemaining`/`ifPresent`, matched
  owner-agnostically so `List.forEach` is covered) discloses `Unknown` — the four-way sync-callback rung
  (conformance `sync_callback_opaque`).
- **⚠ filter/buffered stream `read`/`write`/`skip`/`flush`/`close`** that delegates to a wrapped sink of
  unknown type discloses `Unknown` (compress/vfs2 Monitor/Filter streams).
- **⚠ `AccessController.doPrivileged(action)`** now runs its `PrivilegedAction`/`PrivilegedExceptionAction`'s
  `run()` — the wrapped effect no longer orphaned (vfs2 `PrivilegedFileReplicator`).
- **⚠ value provenance**: a stream-consuming utility (`IOUtils.read`/`copy`/…, Guava streams) that reads a
  stream the method did not itself open discloses `Unknown`; whole-program, a project stream field proven
  bound only to in-scope concrete opens stays precise (construction-carried suppression). Closes the
  `readFully` class as honest disclosure without abandoning the source/sink stance.
- **`candor verify` oracle — coverage crediting**: transitive attribution stops once the stack walk crosses
  an *unanalyzed* frame, so it no longer false-positives on a library's unmodelled-dependency effects (sound,
  zero masking — keys on analyzed-set membership, not string prefixes; a credited frame is disclosed via the
  coverage envelope, not a silent green).
- **cross-package interface dispatch** (interfaceUnion, spec 0.23): a chained interface method resolves to the
  impl's effect across packages.
- Four soundness bugs in the new analysis code, found by adversarial code review, fixed + regression-pinned.

## [0.22.0] — 2026-07-18

Spec floor → **0.22** (the `verify` oracle rung; report/verdict schema unchanged from 0.21). candor-java folds in
a `candor verify` (JVM `-javaagent`) fix: the agent's overload-key pre-pass no longer counts compiler-generated
**synthetic bridge** methods, so a generic/covariant override (e.g. `executeTask(T)` beside the erased
`executeTask(Object)` bridge) keys the same bare name the report uses — closing a spurious cardinal-sin
false-positive that misfired on any generic task/visitor/callable/comparator override. Found on the public corpus
(zip4j's integration suite). Verify-only; report and verdict bytes are unchanged.

⚠ **`candor verify` agent transparency fix — the instrument no longer perturbs the program under test.** The
`-javaagent`'s `EffectTransformer` built its `ClassWriter` with `COMPUTE_FRAMES`, whose `getCommonSuperClass`
resolves supertypes by **class-loading the application's types mid-transform**; force-loading a class whose
supertype is being defined on the same loader raises `LinkageError: attempted duplicate class definition`. On
Apache **commons-io**'s `FileUtilsTest` this broke **194/195** tests — the oracle crashing the code it is meant to
observe. The `Trace.emit` injection is frame-**neutral** (it pushes two constants and pops them via the call — no
branch target, no local), so the javac-emitted stack-map frames stay valid and need no recomputation: the writer
now uses `COMPUTE_MAXS` only, eliminating all mid-transform class-loading. This is strictly better than both prior
states (no crash, and no silent skip of classes an earlier `getCommonSuperClass` couldn't resolve). Found while
measuring the agent's runtime overhead on a real suite (≈1.02× / +2.4 % on commons-io's filesystem tests);
regression-gated by `VerifyOracleTest.agentDoesNotBreakClassLoadingViaFrameRecomputation` (a fixture whose
control-flow merge is over its own subclasses — the minimal reentrancy trigger, confirmed to fail under the old
`COMPUTE_FRAMES` build). Verify-only; report and verdict bytes are unchanged.

⚠ **Classifier: a java.io FILTER-stream `close`/`flush` no longer reads silent-pure** — the runtime oracle found this on Apache commons-compress. A `FilterOutputStream`/`FilterInputStream`/`FilterReader`/`FilterWriter` `close`/`flush` DELEGATES to a wrapped stream of unknown concrete type (reached e.g. via `super.close()` from a filter subclass), performing the actual write/close syscall on a sink candor cannot resolve — so it now reads **`Unknown`** (disclose, never fabricate `Fs`: the wrapped sink may be in-memory). candor already caught the file *open* at the concrete ctor (`new FileOutputStream`); this closes the deferred-*close* half. Conformance-clean; +10 `Unknown` on commons-compress (modest — the pattern is filter-subclass-close, not ubiquitous). Resolves 2 of the 4 commons-compress finds (`CompressFilterOutputStream.close`, `ZipArchiveOutputStream.destroy`). Regression: `StructuralDispatchTest.filterStreamCloseDelegatesToUnknownWrappedSink`.

⚠ **Classifier: an OPAQUE callback handed to a SYNCHRONOUS invoking HOF (`Iterator.forEachRemaining`, `Stream.forEach`, `Optional.ifPresent`, `Iterable`/`Collection`/`Map.forEach`) no longer reads silent-pure** — the runtime oracle found this on Apache commons-compress. candor already disclosed `Unknown` for an opaque task handed to an *executor* (`es.submit(param)`), and edged an *inline* lambda/method-ref (its body captured at the indy) — but an opaque (field/param) `Consumer` handed to a *synchronous* invoking HOF was neither edged nor disclosed → the caller read pure though the HOF invokes the callback for its effect. The `opaqueTaskHandoff` disclosure now also fires for these synchronous invokers (`Rules.SYNC_CALLBACK_INVOKERS`), covering the JDK types and commons-io's `IOIterator.forEachRemaining(IOConsumer)` / `IOStream.forEach` (the exact shape `ArchiveInputStream.forEach` uses). Only OPAQUE args are affected — an inline lambda or a freshly-constructed impl keeps its edged effect (no over-disclosure); full conformance suite green. Regression: `StructuralDispatchTest.syncCallbackInvokerOpaqueArgReadsUnknown`. ⚠ may add `Unknown` to a function passing an opaque callback to such a HOF.

⚠ **Classifier: a `super.method()` call to an effect through a GENERIC intermediate superclass no longer reads silent-pure** — the runtime oracle found this cardinal-sin vein on Apache commons-dbcp2. A super-call compiles to `INVOKESPECIAL owner=<direct superclass>`; when that class does not *declare* the method (it is inherited from higher up — e.g. `PoolableConnection extends DelegatingConnection<Connection> extends AbandonedTrace`, `super.setLastUsed()` → owner `DelegatingConnection`, which inherits `setLastUsed` from `AbandonedTrace` where `Instant.now()` is the `Clock` leaf), candor edged to `owner.method` — a **non-existent node** — so the callee's effect was silently lost and the caller read `pure` (not even `Unknown`). The special/static edge now resolves to the nearest superclass that actually declares the method (via `nearestConcreteSuper`, the same resolution the virtual path uses), falling back to the raw owner when it declares the method itself or the target is external. Fixed 5 of 7 silent Clock under-reports the `candor verify` oracle caught on commons-dbcp2 (the remaining 2 are the harder `_pool.borrowObject → activateObject` framework-callback (A3) class). Regression: `StructuralDispatchTest.superCallThroughGenericIntermediateSuperclassPropagatesEffect`. ⚠ may add a previously-missed effect to a function that made such a super-call.

⚠ **`candor verify` now attributes effects TRANSITIVELY — the oracle falsifies candor's core (transitive) claim, not only leaf classifications.** candor's report is transitive (a function that *reaches* an effect is effectful); the shipped oracle, however, attributed each runtime effect only to the *direct* enclosing method (`Trace.emit(enclosing-fn, effect)`, a transform-time constant). It was therefore **structurally blind to a transitive cardinal sin**: a caller that reaches an effect through a dropped/dynamic edge and is reported `pure` was never tested (the effect landed on the leaf; the caller's observed set was empty ⇒ vacuously held). Demonstrated minimally — seed `middle` (a caller of an `Fs` leaf) as pure and the old oracle reported **0 violations, holds**. `Trace.emit(effect)` now walks the live stack and attributes the effect to the enclosing method **and every analyzed caller on it**, exactly matching candor's transitive report, so a caller-level miss is caught (`app.Main.middle: ran {Fs} but declared {pure}`). Overload-correct: `EffectTransformer` registers each analyzed method's runtime stack key (`owner#name#descriptor` → candor qual) at transform time, since a bare stack frame carries no overload descriptor for the qual. Effect: on Apache commons-io's filesystem suite the oracle now checks **133 functions (was 30)** — the transitive callers, not just the I/O primitives — and still holds with **0 cardinal-sin violations, attribution-complete**. This reintroduces a per-leaf stack walk (the transform-time constant is gone), so verify's runtime overhead rises above the direct mode's ≈1.02×; verify is a test/CI-time falsifier, so correctness (testing the claim candor actually makes) is the right trade. Regression-gated by `VerifyOracleTest.transitiveCallerMissIsCaught`.

⚠ **`candor verify` fails closed on a non-clean `--run`.** A `--run` command that exits non-zero (a crash, or a
failing test suite) may have produced a *partial* trace, so a clean all-clear cannot be certified over it: verify
now adds it to the attribution-gap set (`attributionComplete=false`, **exit 2**), the same posture already used for
a torn trace or a missing callgraph — no more green `exit 0` over a run that did not complete. The honesty invariant
still HOLDS on what *was* witnessed; only completeness is withheld. New **`--allow-run-failure`** flag opts out for a
suite with *expected* failures (effects still fully exercised): the verdict is kept and the non-zero exit only
disclosed (`programExitCode` in `--json`). Previously the child exit was disclosed but never affected the verdict.
Regression-gated by `VerifyOracleTest.nonZeroRunExitFailsClosedUnlessAllowed`.

## [0.19.0] — 2026-07-17

Reason-scoped `Unknown` policies (SPEC §6.2, the reference): `deny E Unknown[reflect,dispatch,indirect,native,unresolved,setup]`
narrows the `Unknown` part of a deny to a fixed reason-class vocabulary (`model.ReasonClass`) projecting the §4
`unknownWhy` reasons, with the `dynamic`/`*` aliases and config `.candor/config` `unknown-alias <name> = <class…>`
names. Bare `deny E Unknown` is unchanged (`Unknown[*]`); an unrecognized reason maps to `unresolved`; the class
propagates transitively (the gate classifies via the string `classify(format())` path, four-way-identical). An
AS-EFF-006 `--gate-json` verdict whose `effects` include `Unknown` carries a **`reasonClass`** array. Report
bytes unchanged. Also ships the **disclosure-completeness battery** (`DisclosureCompletenessTest`) — one fixture
per edge kind asserting resolve-or-disclose (never silently pure). Conformance PART 4 + PART 12 pin it four-way.

## [0.18.0] — 2026-07-16

### spec 0.18 — the trust-trio

candor-java now declares **spec `0.18`** (`SPEC_VERSION`). A pinned-tool-surface rung (no report/verdict
change), closing three ways the tool could quietly mislead — all pinned four-way in the conformance suite:

- **`--strict` advisory-verb CI gate**: `fix-gate`, `gains`, `unverified` are advisory (exit 0); `--strict`
  makes each a CI gate (exit 1 while a finding remains). `gains` rejects a swallowed `--policy` (exit 2),
  naming the scan-time `deny <E> gained` gate (`AS-EFF-005`).
- **mostly-Unknown disclosure**: the scan opener + `tour` never say "nothing hidden" over a ≥⅓-Unknown graph;
  `tour --json` carries an additive `unknown: {count, total}`.
- Hardening from a Fable-model code review: `rejectUnknownFlag` now rejects single-dash typos (`-strict`),
  matching the other engines.

## [0.16.0] — 2026-07-16

### spec 0.17 — the callgraph-aware baseline guard

candor-java now declares **spec `0.16`** (`SPEC_VERSION`; the envelope + `--gate-json` verdict carry it).
The ⟨0.16⟩ rung closes the sharpest supply-chain shape in the baseline regression guard and softens the
Unknown trust marker from a regression into an advisory.

- **⚠ Callgraph-aware existence — pure→effectful is now caught.** Reports OMIT pure functions (§2), so a
  formerly-PURE function that turns effectful used to read as "new code" and escape the guard. The guard
  now keys existence on the baseline CALLGRAPH sidecar (§2.2 — it lists pure leaves), exactly as `gains
  --json`'s `origin` does: a fn that is a graph node (even with an empty baseline effect set) and now
  performs ANY effect is a GAIN → AS-EFF-005 violation (exit 1). A fn genuinely absent from the graph is
  real new code → exempt. **Verdict-affecting**: a baseline whose sidecar is present may now fail a gate
  that previously passed — regenerate baselines (a file-mode `--json` emits the `.callgraph.json` sidecar)
  and review policies.
  - **Sidecar ABSENT** → the guard degrades to report-only existence (the pre-⟨0.16⟩ semantics: a
    formerly-pure fn reads as new; widening on already-effectful fns is still caught), disclosed once on
    stderr. Never a silent narrowing — you are told the guard is weaker.
  - **Sidecar PRESENT-but-corrupt** → fail closed (exit 2), same as a corrupt baseline report: a broken
    sidecar must not silently narrow the guard.
- **Unknown-only gain is advisory, not a regression.** A function whose ONLY gain vs the baseline is
  `Unknown` (the §4 trust marker, not an effect) is dominated by resolution noise on real dependency bumps
  (dispatch-resolution variance; positional `$N` anonymous-class names differ across versions —
  SOUNDNESS-LOG 2026-07-16), so it is collected and disclosed once, never raising AS-EFF-005 or exit 1. A
  mixed real+Unknown gain still fires on the REAL boundary effect, and the violation reports the
  Unknown-filtered gained set (so `Unknown` never surfaces in a violation).

## [0.15.0] — 2026-07-15

### spec 0.15 — the coverage envelope

candor-java now declares **spec `0.15`** (`SPEC_VERSION`; the envelope + `--gate-json` verdict carry it).
The ⟨0.15⟩ rung is the COVERAGE-DESIGN.md surface, reference-implemented here: the κ-coverage ledger —
"what the scan couldn't see" — now travels WITH the artifacts instead of evaporating on stderr, computed
the ONE shared way (`Candor.kappaUncovered`) feeding stderr, envelope, and gate so the surfaces can never
disagree. Pinned by conformance PART 4s.

- **Report envelope `coverage` field** (§2, additive): `"coverage": { "uncovered": [ { "name", "calls" },
  … ] }` — the same names and counts as the per-scan stderr disclosure (which is unchanged). **Omitted
  entirely when nothing is uncovered**, so a fully-covered report is byte-identical to one from a prior
  jar (verified against the 0.13 build). Per-function `invisible` now derives from the same ledger, so
  the envelope and the per-function view can never disagree either.
- **`--gate-json` coverage advisory**: the verdict gains an OPTIONAL `"coverage": { "uncovered": N,
  "packages": […] }` when the ledger is non-empty. **VERDICT-PRESERVING** (the ⟨0.9⟩ provable-purity
  auto-disclosure precedent): `ok`/`violations`/exit are untouched — uncovered deps never fail a gate;
  `deny Unknown` remains the opt-in strict posture. Omitted when fully covered.
- **`gains` re-disclosure**: `gains --json` carries the CURRENT report's envelope `coverage` verbatim
  when present, plus `"coverageDelta": { "nowUncovered", "noLongerUncovered" }` when the baseline's
  uncovered NAME set differs (a dep becoming uncovered between scans is itself a signal) — the reference
  shape for the family. JSON-only — the human TSV is a pinned consumer surface and stays byte-stable;
  exit still always 0.

### Literal-head host extraction from runtime concat

A URL built by RUNTIME string concatenation whose literal LEFT completes the authority
(`new URL("https://api.openai.com/v1/" + p)`) now recovers the host from the bytecode and fires the §1
Llm/Db/Net refinement (was bare Net). Handles both javac concat shapes: `makeConcatWithConstants` (the
indy recipe's literal prefix) and the classic StringBuilder append chain. (`static final String` consts
were already inlined by javac, so those were already sound.) Sound boundaries: a split authority, an
interpolated port, or a dynamic head stay bare Net — no fabrication. Pinned by conformance PART 4r.
**⚠ a refinement-affecting change** — a runtime-concat model/db URL that previously read bare `Net` may
now read `Llm+Net`/`Db+Net`; a policy denying those boundaries can newly fire (in the
soundness-increasing direction).

## [0.14.0] — 2026-07-14

### spec 0.14 — floor alignment (the top-level-initializer rung)

candor-java now declares **spec `0.14`** (`SPEC_VERSION`; the envelope + `--gate-json` verdict carry it).
This is a **floor-alignment-only** bump — **no engine behaviour change**. The ⟨0.14⟩ rung is a
cardinal-sin fix in the ts/swift engines: a module's **top-level / static-initializer effects were
silently dropped as false-pure**. candor-java is the **REFERENCE** for this rung and is already sound —
it attributes a static initializer's effects to a `<clinit>` unit (and constructor effects to `<init>`)
with `unitKind: "initializer"`, which is exactly the fixture behaviour candor-spec's conformance PART 4p
pins. So candor-java needs no code change; it raises its declared `spec` string to keep the family floor
uniform. **Reports and `--gate-json` verdicts are byte-identical to 0.13** — only the `spec` field reads
`0.14`. See the candor-spec `0.14` entry for the rung. **⚠ the `spec` string changed** — a consumer
pinning `spec == "0.13"` must accept `0.14`.

## [0.13.0] — 2026-07-14

### spec 0.13 — the `Llm` effect

candor-java now declares **spec `0.13`** (`SPEC_VERSION`; the envelope + `--gate-json` verdict carry it).
0.13 is a **tier-2 (pinned-tool-surface) rung** (candor-spec §"Conformance tiers"), and this is the
**REFERENCE implementation of the `Llm` effect** — the reference engine leads the rung; the family floor
rises as the siblings land it. `Llm` is a **§6.1 boundary effect that refines `Net`** the way `Db` does: a
model-provider call IS network I/O, so it keeps `Net` and adds `Llm` on top — it contains (via
`isBoundary`), scores in the effect breakdown and salience (the sharp 5-set), and takes policy verbs like
any boundary. Two classification sources feed it:

- **A shared model-host table (`Literals`).** A `Net` call whose host is a known model endpoint is refined
  to `Llm+Net`. The table is hooked into all three host-capture points; it includes the major hosted
  providers and Ollama on loopback `:11434` (a model host on `localhost`/`127.0.0.1`/`::1` only — a plain
  host on that port is not assumed to be a model). Host-predicate rules are first-label matched, not
  substring (e.g. Bedrock matches the `bedrock-runtime`/`bedrock-agent-runtime` inference services, not an
  unrelated host that merely contains the string `bedrock`).
- **A curated JVM model-SDK surface (`Rules`).** The client entry points of the mainstream JVM model SDKs
  — AWS Bedrock runtime (v1 + v2), langchain4j, openai-java, Spring AI, and Vertex AI / GenAI — classify to
  `Llm+Net` at the call.

The policy grammar gains `Llm` as a first-class token: **deny `Llm`** gates a layer off model access,
**allow `Llm`** certifies it against the host literal, and a **masked / non-literal model host fails
closed** (AS-EFF-008) — a model call reached through an opaque host cannot certify. New `LlmEffectTest`
plus `ModelTest` count bumps; the effect enum, containment, salience, and policy paths are all covered.
**⚠ the `spec` string changed** — a consumer pinning `spec == "0.12"` must accept `0.13`. The report
schema is otherwise unchanged: a codebase with no model calls produces a byte-identical report under 0.13.

### Changed

- **The `gains` baseline union is engine-owned.** `resolveReportLocatorAll` now filters sibling expansion
  to `.jvm.json` (plus the exact `<prefix>.json` single-file form), so a FOREIGN engine's callgraph sidecar
  can no longer serve as existence evidence and mint `origin: "new"` where `"unknown"` is correct (a
  foreign engine's quals are systematically absent from a JVM graph). The empty-union fallback that could
  have resurrected a foreign base path is gone.

## [0.12.0] — 2026-07-14

### spec 0.12 — the gains `origin` rung

candor-java now declares **spec `0.12`** (`SPEC_VERSION`; the envelope + `--gate-json` verdict carry it).
0.12 is a **tier-2 (pinned-tool-surface) rung** (candor-spec §"Conformance tiers"): no report-schema or
verdict change — a 0.11 report/verdict is byte-identical under 0.12 — but the **gains `origin` surface**
is now pinned contract: every `gains --json` `byFunction` entry carries `origin` —
`"existing"` (the function was in the baseline report, or is a node of a baseline callgraph sidecar —
shipped effect-free, now reaches Net: the supply-chain alarm), `"new"` (in neither, under a COMPLETE
graph — a feature, a different alarm), or `"unknown"` (existence undecidable — disclosed, never guessed).
Reports omit effect-free functions (SPEC §2), so existence is keyed on the baseline **callgraph
sidecars** — gains unions EVERY report the baseline locator matched, and a sidecar that is absent, or
that exists but fails to read/parse (partial graph), yields `unknown` rather than a false `new`: dropped
evidence must never downgrade "existing function gained an effect" to "new feature". The JSON keeps the
`baseline_version`/`engine_version` provenance fields and discloses an engine-version mismatch (a
"gained capability" may be the engine reclassifying). The human `fn\teffect` TSV is byte-stable.
Mirrors candor-rust `cmd_gains`; pinned four-way by conformance PART 5b (including the partial-sidecar
case). **⚠ the `spec` string changed** — a consumer pinning `spec == "0.11"` must accept `0.12`.

### Changed

- **⚠ Corrupt-report diagnostics for `gains`/`diff`/`containment` moved from stdout to stderr.** All
  three printed `cannot read baseline …` on STDOUT, polluting the `--json` stream (and leaving stderr
  empty). They now relay `load()`'s reason via stderr at exit 2 with stdout untouched, mirroring the
  scan-path relay. A consumer that parsed the diagnostic off stdout must read stderr; a stdout-JSON
  consumer now gets a clean channel (empty on failure) plus the exit code.

## [0.11.0] — 2026-07-13

### spec 0.11 — the surprising-reach opener rung

candor-java now declares **spec `0.11`** (`SPEC_VERSION`; the envelope + `--gate-json` verdict carry it).
0.11 is a **tier-2 (pinned-tool-surface) rung** (candor-spec §"Conformance tiers"): no report-schema or
verdict change — a 0.10 report/verdict is byte-identical under 0.11 — but the **surprising-reach surface**
is now pinned contract: the scan-time opener (the single most surprising transitive reach — a benign-named
function inheriting a boundary effect a few hops away — with a ready-to-run `candor path`), the
`candor tour [N]` verb (the top-N ranked list over a saved report, human + `--json`), the shared salience
floor (Clock/Log/Rand never surface as "surprising"; boundary Net/Exec/Db/Ipc rank above Fs/Env), and
test-code exclusion by the shared module-segment rule (never drops a production `test_connection`, always
drops `*Tests`). Deterministic — same lexicons, scoring, and tie-breaks as the Rust reference, so a
parallel fixture yields the same opener in every language; pinned four-way by conformance PARTs 4f–4j.
**⚠ the `spec` string changed** — a consumer pinning `spec == "0.10"` must accept `0.11`.

### Changed

- **⚠ A corrupt report fails loud, never "nothing hidden".** A bare junk array (`[1,2,3]` — valid JSON,
  wrong shape) used to be parsed as a legacy report, every entry dropped for a missing `fn`, and the empty
  result read as an all-clear at exit 0. `load()` now throws (→ exit 2) whenever a NON-EMPTY report array
  yields zero usable functions, and an unparseable report was already loud. A well-formed empty report
  (`[]` / `"functions": []`) stays a valid pure report at exit 0. Parity with rust/ts/swift; gated
  four-way by conformance PART 4k.
- **`tour` header honours the plural `packages` envelope this engine's own scan emits.** `tour` on a
  candor-java report printed the raw filename in the header because it read only the singular `package`
  key. The plural list now labels the header: one entry verbatim, several by their longest common dotted
  prefix, none shared → basename. Pinned by the conformance 4g addendum.
- **The coverage-ledger marker ships: `classifier doesn't cover`.** The de-κ rewording of the per-scan
  ledger line (documented under 0.10.0 below) landed after the v0.10.0 tag was cut, so this is the first
  release whose binary emits the new marker. Scan-tooling grepping the old `κ doesn't know` line must
  switch.

## [0.10.0] — 2026-07-12

### spec 0.10 — the §3.3.1 canonical query grammar

candor-java now declares **spec `0.10`** (`SPEC_VERSION`; the envelope + `--gate-json` verdict carry it).
The family floor ratchets to 0.10 with the landing of the candor-spec **§3.3.1 canonical query grammar**:
report discovery + the `--report`, `--json`, and `--policy` flags are the pinned invocation surface; the
old positional report/policy forms are **deprecated-but-accepted** (still parsed, no behaviour change).
0.10 is a **tier-2 (pinned-tool-surface) rung** (candor-spec §"Conformance tiers"): no report-schema or
verdict change — a 0.9 report/verdict is byte-identical under 0.10 — but the query grammar is now the
pinned §3.3.1 contract, required of a 0.10-conformant engine and cross-checked by conformance **PART 17**.
Reference engine: candor-java leads the rung. **⚠ the `spec` string changed** — a consumer pinning
`spec == "0.9"` must accept `0.10`; report/verdict bytes are otherwise unchanged.

### Changed

- **Coverage-ledger disclosure reworded — no more Greek `κ` in user/agent-facing output.** The per-scan
  stderr line that names uncovered external packages now reads
  `candor-java: candor's classifier doesn't cover N packages this code calls into — their effects are
  INVISIBLE to the scan (absent from the report, NOT a claim they're pure): …`. The shared machine marker
  is now **`classifier doesn't cover`** (the other engines emit the same marker); the old `κ doesn't know`
  wording is gone from stderr, README, and AGENTS.md. `κ` remains only as internal maintainer vocabulary
  (code identifiers, `soundness/kappa_probe.py`, and this changelog's history). No report/verdict bytes
  change — scan-tooling that grepped the old line must switch to the new marker.

## [0.9.0] — 2026-07-11

### spec 0.9 — the remedial-loop rung

candor-java now declares **spec `0.9`** (`SPEC_VERSION`; the envelope + `--gate-json` verdict carry it).
0.9 is a **tier-2 (pinned-tool-surface) rung** (candor-spec §"Conformance tiers"): no report-schema or
verdict change — a 0.8 report/verdict is byte-identical under 0.9 — but the remedial loop (`fix`/`fix-gate`,
`unverified`, and the gate auto-disclosure below) is now the pinned §3.1/§3.3 contract, required of a
0.9-conformant engine. Reference engine: candor-java leads the rung. **⚠ the `spec` string changed** —
a consumer pinning `spec == "0.8"` must accept `0.9`; report/verdict bytes are otherwise unchanged.

### ✨ Gate scans auto-disclose the provable-purity gap (no need to know to run `unverified`)

A policy scan now emits the `unverified` disclosure automatically as a stderr note: after the gate verdict,
any method in a `pure`/`deny <E>` scope that PASSES but is `Unknown` (an unresolvable call — the classic
fn/closure-injected "port", e.g. a `LongSupplier` domain) is named, with the `deny <E> Unknown <scope>` upgrade
that makes the layer PROVABLY clean. Closes the discovery gap — an author learns their "pure" layer isn't
*provably* pure without knowing the `unverified` command exists. **Advisory only**: a note, never a violation,
so the exit code, gate verdict, and `--gate-json` are untouched. Emitted from `Policy.checkPolicy` after the
AS-EFF-006 loop. Mirrors candor-scan/ts/swift (four-engine parity). Existing gate/smoke tests unchanged.
The gate note and `unverified` share ONE predicate (`Policy.unverifiedHoleRule` + `Policy.ruleUpgrade`) — a
single definition of a hole, so the two disclosure paths cannot drift (PART 12d pins it).

## [0.8.14] — 2026-07-11

### ✨ `unverified` — the provable-purity disclosure ported here (four-engine parity)

Ports candor-query's `unverified` (candor-query 0.8.10): a `pure`/`deny <E>` layer PASSES a function that has
no such effect — but if that function is `Unknown` (an unresolvable call, e.g. a fn/closure-injected port), the
pass is UNVERIFIED. Discloses each such function in a governed layer + the `deny <E> Unknown <scope>` upgrade
that makes the layer PROVABLY clean. `--strict` → exit 1. JSON `{ok, unverified[]}`. Byte-for-byte the same
disclosure as the other engines, pinned four-way by conformance PART 12c. Read-only; gate verdict untouched.

## [0.8.13] — 2026-07-11

### `fix`: the no-clean-hoist advice names the port purity hierarchy (soundness investigation)

Following the fix-loop eval's finding that models reach for a TRAIT port (which candor's gate rejects — it
resolves the dispatch back to the effect-performing impl), an empirical investigation (eval/fixloop/DISPATCH-
NOTE.md) confirmed candor's behaviour is CORRECT (accepting a trait port would silently under-report the effect
the layer reaches at runtime — the cardinal sin), and pinned the three fix shapes' distinct classifications:
trait dispatch → the effect (resolved); fn/closure value → Unknown; plain data → pure. The no-clean-hoist
advice now names the hierarchy: (a) hoist + thread DATA = provably pure (recommended); (b) fn/closure injection
clears `deny E` but leaves an Unknown hole a `deny E Unknown` policy would flag; (c) a trait port doesn't clear
the gate. Text-only; no gate change (the resolution is sound). A candor-scan test guards the classification.

## [0.8.12] — 2026-07-11

### `fix`: no-clean-hoist advice rewritten (eval-driven — the remedy was steering agents wrong)

The fix-loop eval (candor-rust/eval/fixloop) measured that on the no-clean-hoist case candor's remedy did NOT
help and HURT weaker models (fable 60% vs control 100%): agents followed the literal "introduce a PORT (a
trait)" advice and wrote a trait port, which candor's OWN gate then rejected — it resolves the trait dispatch
back to the effect-performing impl, so the layer still violates. And "NO CLEAN HOIST" was computed on the
existing graph, so it wrongly declared impossible the simplest valid fix (add a thin composition root above
the layer). The advice now (a) LEADS with the composition-root hoist, and (b) recommends fn/closure injection
with candor's trait-dispatch caveat ("a trait port whose impl performs the effect still trips the gate").
Text-only (the cut/JSON is unchanged; conformance PART 12b still MATCHES). Re-running the eval: the fixed
remedy recovers the treatment arm to 100% across all four models (fable 60% → 100%). See eval/fixloop/RESULTS.md.

## [0.8.11] — 2026-07-11

### `fix`: the sandwiched-layer case is now handled (last correctness gap closed)

When an ALLOWED layer is CALLED BY a forbidden one (`D1 → A → D2 → site`, deny on the D layer), hoisting the
effect to the nearest allowed frontier `A` would leave `D1` still inheriting it. `cleanHoist` is now `false`
in that case (a forbidden fn calls into the frontier), with a message that names the sandwich and offers the
port/relax options — instead of a misleading "hoist to A". Detected in the same upward climb that gathers
`hoistHigher`; identical across all four engines, pinned four-way by conformance PART 12b's sandwiched
sub-check. Read-only; additive.

## [0.8.10] — 2026-07-11

### `fix`: cross-engine parity fixes (from a high-effort /code-review)

- **Start resolution** now prefers a name match that PERFORMS the effect (so `fix save Net` resolves to the
  effectful `Repo.save`, not a pure `Cache.save`) — matching the other engines; previously a false "nothing
  to hoist" all-clear was possible.
- **Inline-`calls` fallback**: when the `.callgraph.json` sidecar is absent (stdout report, hand-authored,
  cleaned), `fix`/`fix-gate` now fall back to the report entries' inline `calls` (via the new `fixGraph`
  helper) instead of computing over an empty graph and emitting a degenerate "no clean hoist" — matching
  candor-query/swift and the sibling `callers` command.
- **`byName`-absent caller** in the up-walk is now skipped (a pure callgraph-only node never routes the
  effect), matching candor-swift.

## [0.8.9] — 2026-07-11

### `fix`/`fix-gate`: the higher-hoist trade-off (FIX-SPEC's last refinement)

Each remedy gains `hoistHigher` beside `hoistTo`: the allowed-layer transitive callers of the minimal
frontier that also route the effect — the places you could originate it *further up*. The text surfaces the
trade-off (hoisting higher keeps the frontier pure too, threading through more signatures). `hoistTo` (the
minimal fix) is unchanged. Byte-for-byte identical to candor-query/ts/swift, pinned by conformance PART 12b.
Read-only, additive; no report/verdict change.

## [0.8.8] — 2026-07-11

### ✨ `fix` / `fix-gate` — the boundary fix reaches the JVM reference engine (FIX-SPEC P3)

The remedial capability shipped in candor-query (candor fix) now has a native candor-java port — the
reference engine, where the layer model is richest. When a method performs an effect its architecture layer
forbids, `fix <report> <method> <Effect> [policy]` computes the *architectural remedy*: the direct call site
to hoist, the forbidden-layer methods that become pure and thread the value, and the nearest allowed-layer
caller to perform the effect — plus the policy-relax alternative. `fix-gate <report> [policy]` does it for
every deny/`pure` (AS-EFF-006) crossing at once, collapsing the inheritors of one root cause to a single
plan. Text or `--json`. Byte-for-byte the same remedy shape as candor-query, verified on real JVM bytecode.

The cut is **site-anchored**: it walks *up* from the direct effect site through the denied layer, so the
pure span is the same regardless of which inheriting method triggered it (root-independent) — the two domain
methods of a crossing collapse to one identical remedy. `integrations/claude-code/candor-review.sh` (the JVM
edit-time loop) now folds the plan into the block message: on an AS-EFF gate failure with a policy set, it
calls `$CANDOR fix-gate` and appends the remedy under the finding, so the agent self-corrects toward the
right architecture. Read-only, no report-byte or verdict change; advisory (the gate re-scan stays the ground
truth). Six tests in `FixGateTest` pin the collapse, the single-method cut, the clean case, and the
fail-loud policy contracts.

## [0.8.7] — 2026-07-10

Documentation-and-identity release; no report-byte or verdict changes.

- The embedded agent contract (AGENTS.md, served by `--agents`) now documents `--gate-json`,
  `.candor/config`, the $-scope-segment rule, pure-vs-Unknown, and the diff/gains exit contract;
  version examples became placeholders so they cannot drift.
- README: candor-java correctly self-identifies as the family's reference engine (the header
  wrongly deferred to a "Rust reference"); install block hoisted to the first screen; smoke gains
  five identity drift-gates (incl. a ban on the string "Rust reference").
- Tests renamed by feature (KappaBatch24/28-31 → Hibernate/LegacyEnterprise/Utility/Jackson/LongTail
  — provenance kept in javadocs); the fabrication probe's header follows the family cardinal-sin
  ruling (the silent under-report owns the term).

## [0.8.6] — 2026-07-09

- ⚠ **Policy scope segments now split on the `$` nested-type boundary** (the family §6.2 ruling,
  matching the query name ladder): `deny Net client` / `forbid app -> repo` now bite JVM nested
  classes (`Outer$client`). A scope name that previously matched only packages may now match
  nested types — review policies on upgrade.
- ⚠ **`CANDOR_STRICT` gate fix (AS-EFF-001/002/003)**: `checkConformance` lacked SPEC §6's
  program-entry-point exemption, so AS-EFF-001 fired on the composition root (`main` legitimately
  mints the capability bundle). Found by the first-ever coverage measurement — the gate had zero
  test coverage in any harness; it now has 12 JUnit pins + a smoke section.
- ⚠ **`diff`/`gains` exit parity**: `diff` exits 1 on a gained effect when baseline/engine
  producing versions match (a mismatch discloses and exits 0), matching candor-ts.
- **Structural — byte-identical** (996-file corpus-proven, *not* verdict-affecting): `analyze()`
  decomposed into per-instruction-kind handlers with explicit context threading; rule tables in
  `Rules.java`; one `TestCompiler`; review-round test files renamed by feature; dead code removed.
- Coverage-wave pins: taint at control-flow joins, ~500 classifier table rows with
  anti-fabrication twins, `--help`/`--version`, stdout report purity, hostile dep-report shapes.

## [0.8.5] — 2026-07-09

- ⚠ **Fail-closed sweep** — previously-green failure paths now exit 2 (intentional): an unwritable
  `--gate-json` verdict path fails the run; a `CANDOR_DEPS` entry naming no readable file, an
  unwalkable deps dir, or an unparseable dep report fails the run (was: every call into the dep
  silently read pure); an unwritable `--json` report path prints one diagnostic line and exits 2.
- **Performance**: the classifier's single ~27KB method exceeded HotSpot's JIT limit, so the
  hottest path in every scan ran interpreted; now a per-package dispatch — verified
  **byte-identical** by a 19.5M-triple differential oracle plus a 330-jar corpus; ~16% faster
  full-corpus scans.
- **Spec §2.1 / §3.4 parity**: `diff`/`gains` disclose a producing-version mismatch
  (`baseline_version`/`engine_version` + a stderr warning) and still answer; relative
  `.candor/config` values resolve against the config's home directory, never the CWD; the CWD
  discovery fallback is gone.
- Tests/CI: `--parallel` smoke coverage; report/verdict schema-shape tests; the kappa_libs +
  mutation probes run weekly (the mutation probe had rotted to 3/14 — re-anchored, 14/14).
  Conformance: all 16 cross-engine parts MATCH.

## [0.8.4] — 2026-07-08

- ⚠ **Soundness patch — six cardinal-sin regressions in 0.8.3's κ batches 28–31** (found by a
  high-effort code review; 0.8.3 users should upgrade). Fabrications removed (false effect on pure
  code): AWS `AmazonS3URI` accessors, Redisson pure members, commons-io pure path helpers, jjwt
  no-arg `parser()` factories, `StopWatch.create()`. Silent-pure removed: the blanket
  `com.amazonaws` coverage grant silenced unmodeled v1 facades (`DynamoDBMapper.save` read pure) —
  unmodeled AWS/commons-io members now disclose `invisible`.
- ⚠ **Baseline guard fail-closed**: a corrupt/unparseable baseline now fails the run (exit 2)
  instead of silently disabling the guard.
- Every fix has an anti-fabrication test twin; jsoup/gson reports byte-identical to 0.8.3 (the
  carve-outs only move the buggy members).

Older releases: see [GitHub releases](https://github.com/tombaldwin/candor-java/releases).
