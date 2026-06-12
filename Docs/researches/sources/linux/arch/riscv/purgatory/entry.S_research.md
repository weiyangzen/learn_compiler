# Research: sources/linux/arch/riscv/purgatory/entry.S

## Purpose
This file is the assembly entry point of the RISC-V purgatory runtime that executes between the old and new kernels during kexec.

## Important APIs/Data Structures
The exported symbol is `purgatory_start`. The file also defines a small private stack buffer `.Lstack` and the data symbol `riscv_kernel_entry`, which holds the target kernel entry address.

## Control Flow
`purgatory_start` initializes `sp` to the private stack, saves the current hart ID and FDT physical address from `a0`/`a1` into `s0`/`s1`, calls the C function `purgatory`, then restores `a0` and `a1`, loads `riscv_kernel_entry` into `a2`, and jumps to the new kernel with `jr a2`.

## Dependencies
The file depends on the purgatory C runtime providing `purgatory()` and on external setup code populating `riscv_kernel_entry`. It uses standard RISC-V calling conventions and kernel assembly macros from `<asm/asm.h>` and `<linux/linkage.h>`.

## Integration Points
This is the first executed code in the purgatory image and the direct bridge from checksum verification to transfer into the replacement kernel image.

## Risks
The stack is minimal and statically embedded, so purgatory code must remain simple. Any failure to preserve the hart ID, FDT pointer, or target entry address would break the new kernel boot sequence.

## Test/Build Signals
The presence of `SYM_CODE_START(purgatory_start)` and `SYM_DATA(riscv_kernel_entry, .quad 0)` are the key build integration points. Runtime success is binary: either the new kernel starts with the expected arguments or the handoff fails.
