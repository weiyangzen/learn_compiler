# Research: sources/llvm-project/clang/test/SemaCXX/exceptions.cpp

Source group: `group-006072-c8e5acb67a61`
Grouped report: `Docs/researches/groups/group-006072-c8e5acb67a61_research.md`

## `sources/llvm-project/clang/test/SemaCXX/exceptions.cpp`
- Purpose: comprehensive C++ exception semantic tests for `try`/`catch`, `throw`, jump restrictions, constructor function-try-blocks, exception specifications, handler ordering, abstract/incomplete types, and VLA catches.
- Important configuration: split runs for pre-C++17 and C++17+, with `-fcxx-exceptions -fexceptions`.
- Important symbols: incomplete `A`, `Abstract`, `BadReturn`, namespaces `Decay`, `HandlerInversion`, `ConstVolatileThrow`, `ConstVolatileCatch`, `PR28047`.
- Dependencies/integration: touches exception object type formation, catch parameter legality, control-flow analysis across try/catch scopes, function-try-block rules, old dynamic exception specifications, and handler reachability.
- Risks: wide surface area and version sensitivity; note-heavy control-flow diagnostics are especially brittle.
- Study notes: `jumps()` is the key CFG/control-flow regression section, while `HandlerInversion` documents Clang’s reachability warning policy for catch clauses.
