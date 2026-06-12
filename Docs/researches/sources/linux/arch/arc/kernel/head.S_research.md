# Research: sources/linux/arch/arc/kernel/head.S

## Purpose
Provides the ARC reset entry path, very early CPU/cache setup, BSS clearing, U-Boot handoff capture, and secondary-CPU first instructions.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
Boot starts at `res_service` and `stext`, programs the vector base, configures caches and early ISA state, clears `.bss`, stores U-Boot handoff arguments, installs `init_task` as current, and jumps into `start_kernel`. Secondary CPUs enter through `first_lines_of_secondary` after platform gating.

## Dependencies
- Includes: <linux/linkage.h>, <asm/asm-offsets.h>, <asm/entry.h>, <asm/arcregs.h>, <asm/cache.h>, <asm/dsp-impl.h>, <asm/irqflags.h>

## Integration Points
This is the first code linked into the ARC kernel image. It hands control to `setup.c`, `smp.c`, and the rest of the Linux boot pipeline.

## Risks
Almost every assumption here is pre-MMU and pre-console. Cache policy, stack setup, DT/U-Boot argument capture, and SMP gating all have to be right before normal debugging facilities exist.

## Test/Build Signals
Boot-critical path. Errors surface as very early hangs, broken SMP bring-up, or corrupted command-line/DT state.
