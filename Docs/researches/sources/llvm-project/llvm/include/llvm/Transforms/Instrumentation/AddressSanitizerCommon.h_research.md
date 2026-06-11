# Research: sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/AddressSanitizerCommon.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/AddressSanitizerCommon.h`
- Purpose: shared ASan/HWASan support declarations.
- Important symbols: `getAddressSanitizerParams`, `removeASanIncompatibleFnAttributes`.
- Dependencies/integration: consumes target triple/word size to compute shadow mapping parameters; function-attribute cleanup explicitly handles incompatibilities with inserted instrumentation.
- Risks/study notes: these helpers sit on the boundary between IR instrumentation and target/runtime mapping; attribute stripping can affect optimization assumptions downstream.
