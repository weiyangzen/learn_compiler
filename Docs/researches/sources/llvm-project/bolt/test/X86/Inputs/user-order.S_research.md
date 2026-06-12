# Research: sources/llvm-project/bolt/test/X86/Inputs/user-order.S

## Purpose
This input defines a cluster of tiny functions and labels for tests that validate user-specified or inferred function ordering with adjacent symbols and fall-through-like layout.

## Important APIs/Data Structures
The important symbols are `_a`, `_b`, `_f`, `_e`, `_d`, `_c`, `main`, and `_start`. The local label `a` appears inside `_f` and is also referenced by `_b` with `jnz a`.

## Control Flow
`_a` tests `%edx`; `_b` conditionally jumps to label `a`; `_f` defines `a` and then continues through `_e`, `_d`, and `_c` symbol boundaries before `.cfi_endproc`. `_start` jumps to `main`.

## Dependencies
The file depends only on x86-64 assembly, assembler symbol typing, CFI directives, and absolute memory references such as `mov 0, %r9`.

## Integration Points
It is intended as an input to BOLT ordering tests where symbol order, function starts, and local labels affect how the binary is partitioned and emitted.

## Risks
Adjacent global symbols inside one CFI region can confuse function boundary discovery. The `jnz a` reference can also be misread if symbol and local label namespaces are not handled carefully.

## Test/Build Signals
Assembly should produce function symbols in the declared order, and BOLT/objdump-based tests should verify the resulting layout rather than runtime behavior.

