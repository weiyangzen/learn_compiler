# Research: sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/AddressSanitizerOptions.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/AddressSanitizerOptions.h`
- Purpose: defines ASan policy enums shared by instrumentation APIs.
- Important symbols: `AsanDtorKind`, `AsanCtorKind`, `AsanDetectStackUseAfterReturnMode`.
- Dependencies/integration: small config-only header used by pass constructors.
- Risks/study notes: enum values like `Invalid` suggest external parsing/validation paths use this type directly.
