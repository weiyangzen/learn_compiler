# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vnclipu-out-of-range.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vnclipu-out-of-range.c`
- Purpose: Unsigned counterpart to `vnclip-out-of-range.c`, verifying compile-time rejection of immediate value `5` for `vnclipu`.
- Symbols/config: Same `-verify` setup and feature set; tests `__riscv_vnclipu_*` across unmasked, masked, and policy variants for `u32m1`.
- Integration/risk/study: Confirms that signed and unsigned narrowing-clip builtins share the same immediate-range enforcement. Useful for frontend builtin validation, but it does not exercise emitted IR or runtime behavior.
