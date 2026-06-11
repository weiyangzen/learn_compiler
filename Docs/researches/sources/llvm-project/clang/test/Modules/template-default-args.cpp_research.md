# Research: sources/llvm-project/clang/test/Modules/template-default-args.cpp

Source group: `group-005841-138995ee7dca`
Grouped report: `Docs/researches/groups/group-005841-138995ee7dca_research.md`

## `sources/llvm-project/clang/test/Modules/template-default-args.cpp`
- Purpose: stress test for template default argument reachability across module boundaries, including redeclarations, forward declarations, aliases, and deferred lookup contexts.
- Important symbols/configuration: top-level templates `A` through `J`, plus later uses of `A<>`, `B<>`, `C<>`, `D<>`, `E<>`, `G<>`, `H<>`, `I<>`, `J<>`, `L<>`; `BEGIN`/`END` wrap the test inside or outside a namespace.
- Dependencies/integration: depends on `b.h`, `d.h`, `c.h`, and notes from `a.h` under `Inputs/template-default-args`; `DeferredLookup` exercises alias defaults during template instantiation.
- Risks/study notes: core risk is separating “template is known” from “default argument definition is reachable”; the warnings/errors document exactly where modules must preserve default-argument provenance.
