# Research: sources/llvm-project/clang/include/clang/Basic/arm_immcheck_incl.td

Source group: `group-004794-86250128c0b8`
Grouped report: `Docs/researches/groups/group-004794-86250128c0b8_research.md`

## `sources/llvm-project/clang/include/clang/Basic/arm_immcheck_incl.td`
- Purpose: declares reusable TableGen classes and enumerated immediate-check kinds for ARM intrinsic argument validation.
- Important symbols/configuration: `ImmCheckType<int>`, many predefined check kinds (`ImmCheck0_31`, lane index, shifts, rotations, exact small ranges, etc.), and `ImmCheck` tying an immediate argument index to a check kind and optional type-context argument.
- Dependencies/integration: shared include for ARM intrinsic `.td` files such as FP16 and likely NEON/SVE/MVE definitions; centralizes operand-range validation metadata for generated builtin checking.
- Risks/study notes: comments distinguish SVE versus NEON interpretation of `container_size`; wrong `TypeContextArgIdx` or reused check kind can create target-dependent validation bugs that only surface for certain element widths or vector sizes.
