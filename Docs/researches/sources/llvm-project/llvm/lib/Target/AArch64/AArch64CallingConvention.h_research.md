# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64CallingConvention.h

Source group: `group-006398-2a760be881a2`
Grouped report: `Docs/researches/groups/group-006398-2a760be881a2_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64CallingConvention.h`
- **Purpose:** declaration surface for AArch64 calling-convention entry points used by codegen and the generated calling-convention tables.
- **Key symbols/config:** exported analyzers for AAPCS, Darwin, Win64, Arm64EC vararg/thunk/CFGuard, GHC, Preserve-None, plus return-path analyzers like `RetCC_AArch64_AAPCS`, `RetCC_AArch64_Arm64EC_Thunk`, and `RetCC_AArch64_Arm64EC_CFGuard_Check`.
- **Dependencies/integration:** includes `llvm/CodeGen/CallingConvLower.h`; function signatures match the standard LLVM `CCAssignFn` shape and must stay synchronized with generated and manually implemented handlers.
- **Integration role:** this header is the stable ABI boundary between TableGen-generated CC code, custom C++ helpers, and target lowering code that selects a calling-convention entry point.
- **Risks:** declarations only, but signature drift would break generation or dispatch silently at compile time; Arm64EC-related entry points are numerous and easy to mismatch.
- **Study notes:** useful as a compact map of supported AArch64 ABI variants before diving into the `.td` rules.
