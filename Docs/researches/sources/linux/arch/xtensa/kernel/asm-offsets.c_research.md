# Research: sources/linux/arch/xtensa/kernel/asm-offsets.c

## Purpose
- Generates C-to-assembly offset constants for Xtensa exception frames, task and thread state, MM structures, debug tables, and optional hibernation structures.

## Important APIs/Data Structures
- `DEFINE()` / `OFFSET()` entries for `struct pt_regs`, `task_struct`, `thread_info`, `thread_struct`, `mm_struct`, `page`, `debug_table`, `exc_table`, and `struct pbe` when hibernation is enabled.

## Control Flow
- The `main()` function is executed only by the build system to print offset metadata; no runtime code is produced.
- Conditional sections preserve config-dependent fields such as stack canaries, call0-probe state, coprocessor save areas, hw-breakpoint debug state, and hibernation page-buffer entries.

## Dependencies
- Depends on the same headers as the assembly files that will later consume the generated offsets.

## Integration Points
- Feeds `asm-offsets.h`, which is included throughout Xtensa assembly sources such as `entry.S`, `align.S`, `coprocessor.S`, and `head.S`.

## Risks
- Offset-generation drift causes catastrophic but non-obvious runtime corruption because assembly would read the wrong fields while still assembling successfully.

## Test/Build Signals
- Build signal is successful generation of `asm-offsets.h` with no stale references.
