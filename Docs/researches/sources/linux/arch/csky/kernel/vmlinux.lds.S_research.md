# Research: sources/linux/arch/csky/kernel/vmlinux.lds.S

## Purpose
This assembly source implements low-level architecture glue in `sources/linux/arch/csky/kernel/vmlinux.lds.S`. It provides symbols, instruction sequences, or section contents that cannot be expressed safely in C and that must match the processor ABI exactly.

## Important APIs/Data Structures
Key symbolic constants: `VBR_BASE`. Direct dependencies exposed in the file include `asm/vmlinux.lds.h`, `asm/page.h`, and `asm/memory.h`.

## Control Flow
Execution begins at named assembly entry symbols, then proceeds through explicit register, stack, and branch sequences. Because the file works at ABI level, ordering is determined entirely by the instruction stream and section placement.

## Dependencies
Header-level dependencies: `asm/vmlinux.lds.h`, `asm/page.h`, and `asm/memory.h`. Conditional behavior is gated by `CONFIG_HAVE_DTCM`, `CONFIG_HAVE_TCM`, and `CONFIG_ITCM_NR_PAGES`.

## Integration Points
This assembly artifact integrates at ABI boundaries: boot code, exception vectors, VDSO consumers, or probe infrastructure rely on its exact exported symbol layout and instruction encoding.

## Risks
Assembly is fragile to calling-convention drift, relocation mistakes, and instruction encoding errors; failures often surface as early boot hangs or corrupted control flow.

## Test/Build Signals
Signals are successful assembly/link, booting far enough to execute the symbol path, and any subsystem tests that traverse the entry sequence. Important coverage should include configurations gated by `CONFIG_HAVE_DTCM`, `CONFIG_HAVE_TCM`, and `CONFIG_ITCM_NR_PAGES`.
