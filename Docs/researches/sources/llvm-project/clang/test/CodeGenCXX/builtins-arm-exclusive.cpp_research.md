# Research: sources/llvm-project/clang/test/CodeGenCXX/builtins-arm-exclusive.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/builtins-arm-exclusive.cpp`
- Purpose: ensures ARM/AArch64 exclusive access builtins lower to the correct target intrinsics.
- Key pieces: `__builtin_arm_ldrex`, `__builtin_arm_strex`, and ARM-only `__builtin_arm_ldrexd` / `__builtin_arm_strexd`; globals `b` and `c`.
- Integration / risks / study notes: validates target split between `llvm.arm.*` and `llvm.aarch64.*`, including 64-bit pair packing/unpacking on 32-bit ARM; target-specific and ABI-sensitive.
