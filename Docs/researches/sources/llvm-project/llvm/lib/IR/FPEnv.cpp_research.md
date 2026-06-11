# Research: sources/llvm-project/llvm/lib/IR/FPEnv.cpp

Source group: `group-006349-846b3683606c`
Grouped report: `Docs/researches/groups/group-006349-846b3683606c_research.md`

## `sources/llvm-project/llvm/lib/IR/FPEnv.cpp`
- Purpose: converts textual floating-point environment encodings to enums and maps IR instructions/calls to constrained FP intrinsics.
- Important symbols: `convertStrToRoundingMode`, `convertRoundingModeToStr`, `convertStrToExceptionBehavior`, `convertExceptionBehaviorToStr`, and `getConstrainedIntrinsicID`.
- Dependencies/integration: uses `StringSwitch`, FP enums, `Instruction` opcodes, `IntrinsicInst`, and the generated `ConstrainedOps.def` tables.
- Risks: string mappings are exact; unsupported strings return `std::nullopt`; `FCmp` is forced to the non-signaling constrained intrinsic, which is a policy choice callers must know.
- Study notes: `getConstrainedIntrinsicID` is table-driven for most ops and special-cased for `FCmp` plus intrinsic-call remapping.
