# Research: sources/linux/arch/alpha/boot/head.S

## Purpose
`head.S` provides the Alpha assembly entry points for the boot stubs. It supplies the first instruction executed by the BOOTP image, firmware/PAL helper trampolines, and the stack relocation routine used by the C loaders.

## Important APIs/data structures
- `__start`: loader entry point that sets up `gp`, calls `start_kernel`, and halts if control returns.
- `wrent`, `wrkgp`, `tbi`, `halt`: thin wrappers around PAL calls (`PAL_wrent`, `PAL_wrkgp`, `PAL_tbi`, `PAL_halt`).
- `switch_to_osf_pal`: saves volatile state, stores the current KSP in the PCB, passes arguments expected by PAL, executes `PAL_swppal`, then restores registers on return.
- `move_stack`: copies the current stack page content to a new page while preserving the intra-page stack offset, then updates `$30`.
- PAL constants come from `asm/pal.h`.

## Control flow
Execution starts at `__start`, which establishes the global pointer via `ldgp`, jumps into the C `start_kernel`, and halts if the C path unexpectedly returns. `switch_to_osf_pal` builds a stack frame, spills caller-visible registers, writes the KSP into the provided PCB, branches into `PAL_swppal`, and resumes through its restore path if the PAL call returns. `move_stack` computes the low-page offset of the current stack pointer, forms the replacement stack pointer in the target page, copies quadwords until the page offset wraps, and then switches to the new stack.

## Dependencies
- `asm/pal.h` for PAL opcodes.
- C entry points and data contracts from the boot loaders (`start_kernel`, PCB layout).
- The Alpha calling convention and boot-time linker-provided GP setup.

## Integration points
- Called by `bootp.c`, `bootpz.c`, and `main.c` for PAL switching and stack relocation.
- Exposes low-level PAL service wrappers that can be reused by other early boot code.
- Encodes the contract that the boot C code passes PCB pointers and the new virtual page table base in Alpha argument registers.

## Risks
- Any mismatch between this assembly’s register assumptions and the C PCB/HWRPB structures would break boot very early.
- `move_stack` copies one page based on current stack-page residency; stack growth beyond that assumption would not be preserved.
- If `start_kernel` returns, the code halts immediately, so there is no fallback path.

## Test/build signals
- This file is assembled into every Alpha boot stub, making successful linkage and boot smoke-testing the primary validation path.
- Symbol exports (`__start`, `switch_to_osf_pal`, `move_stack`) are consumed directly by the boot C files, so missing-symbol build failures are immediate.
