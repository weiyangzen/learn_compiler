# Research: sources/llvm-project/clang/test/Driver/darwin-dsymutil.c

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-dsymutil.c`
- Purpose: tests Darwin `dsymutil` phase insertion, bindings, and output naming, including multi-arch `lipo` flows.
- Important config: `-ccc-print-phases`, `-ccc-print-bindings`, multiple `-arch`, `-g`, `-dsym-dir`, and link-arg-preserving multiarch output names.
- Integration role: debug-symbol post-link pipeline specification for Darwin.
- Risks/study notes: very valuable for studying phase graph structure: compile -> per-arch link -> lipo -> dsymutil, with dsymutil omitted when only linking an existing object.
