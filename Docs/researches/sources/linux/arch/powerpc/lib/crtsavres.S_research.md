# Research: sources/linux/arch/powerpc/lib/crtsavres.S

## Purpose
This file supplies compiler-facing save/restore helper routines for GPRs and vector registers, matching PowerPC ABI conventions used by GCC or the linker for out-of-line prologue/epilogue support.

## Important APIs/Data Structures
It defines many global helper symbols such as `_savegpr_*`, `_restgpr_*`, `_restgpr_*_x`, `_savegpr0_*`, `_restgpr0_*`, `_savevr_*`, and `_restvr_*`. There is no higher-level data structure; the interface is the precise stack-frame layout implied by the ABI.

## Control Flow
The file is mostly straight-line save or restore sequences. Each label saves or restores a suffix of nonvolatile registers and then falls through to the next label, minimizing code size. `_rest*_x` variants also restore LR and the stack pointer before returning. Altivec helpers save and restore vector registers from a caller-supplied area. The file contains conditional organization for 32-bit, 64-bit, and size-optimized builds.

## Dependencies
It depends on `asm/ppc_asm.h`, the PowerPC calling convention, and toolchain behavior around out-of-line save/restore generation.

## Integration Points
These routines are linked into the architecture library so compiler-generated calls and module link steps can resolve them. The makefile comment notes they are especially relevant for older linkers and PPC64 module handling.

## Risks
This file is pure ABI glue. Any offset error or missing symbol would break prologues/epilogues across unrelated code, often as silent register corruption. Toolchain assumptions are explicitly part of the contract.

## Test/Build Signals
The makefile includes `crtsavres.o` on `CONFIG_PPC32` and may force it into `always-*` for PPC64 modules on toolchains without `--save-restore-funcs`. The comments about linker behavior are the strongest build-time signal.
