# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-vls-bitwise-ops.c

Source group: `group-005711-8f3bb97e96e2`
Grouped report: `Docs/researches/groups/group-005711-8f3bb97e96e2_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-vls-bitwise-ops.c`
This is the fixed-VLEN companion for bitwise operators, verifying `&`, `|`, `^`, and `~` on integer RVV types under the same `+zve64d`, `+f`, `+d`, fixed-`vscale=4` setup. The key symbols are the `fixed_int*`/`fixed_uint*` typedefs and the expected `and`/`or`/`xor` IR after scalable-to-fixed extraction; float typedefs exist but are unused here, and the main risk is narrow coverage since there are no scalar, compound-assignment, or mask-result variants.
