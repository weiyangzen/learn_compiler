# Research: sources/linux/kernel/bounds.c

## Purpose
`bounds.c` is a generated-header helper. It emits assembler-visible `DEFINE()` constants that the kernel build post-processes into `include/generated/bounds.h`.

## Important APIs/Data Structures
- Defines `__GENERATING_BOUNDS_H` and `COMPILE_OFFSETS` before including kernel headers.
- Uses `DEFINE(name, value)` from `linux/kbuild.h` to expose constants.
- Emits page, zone, CPU, spinlock, and LRU generation bit-width values.

## Control Flow
The build compiles and runs/extracts `main()`. `main()` calls `DEFINE()` for `NR_PAGEFLAGS`, `MAX_NR_ZONES`, optional `NR_CPUS_BITS`, `SPINLOCK_SIZE`, and LRU generation fields, then returns zero.

## Dependencies
- Header constants from `linux/page-flags.h`, `linux/mmzone.h`, `linux/log2.h`, and `linux/spinlock_types.h`.
- Kbuild extraction machinery from `linux/kbuild.h`.
- Configuration symbols `CONFIG_SMP`, `CONFIG_NR_CPUS`, and `CONFIG_LRU_GEN`.

## Integration Points
- Consumed by the kernel build system, not by runtime kernel code.
- Produces constants used by generated headers and possibly assembly/preprocessor code elsewhere.

## Risks
- Header include ordering matters because the file compiles in a special generation mode.
- Config-specific constants must remain available under the exact `#ifdef` guards used here.
- Incorrect definitions can silently break generated offsets or bit widths in later compilation phases.

## Test/Build Signals
- The primary signal is a successful `bounds.s`/`bounds.h` generation step in kbuild.
- Config matrix coverage should include SMP and non-SMP, plus `CONFIG_LRU_GEN` enabled and disabled.
