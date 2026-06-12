# Research: sources/linux/arch/arm/kernel/asm-offsets.c

## Purpose
Generates numeric offsets and constants that ARM assembly files consume through generated `asm-offsets.h`. The file exists to keep hand-written assembly synchronized with C structure layouts.

## Important APIs/Data Structures
Uses `DEFINE()`/`BLANK()` from `linux/kbuild.h` to emit symbols. Reads offsets from `task_struct`, `thread_info`, `pt_regs`, `svc_pt_regs`, `machine_desc`, `proc_info_list`, `sleep_save_sp`, `mpu_rgn*`, `l2x0_regs`, and `kexec_relocate_data`.

## Control Flow
`main()` is a linear emitter. It conditionally emits groups gated by Kconfig such as `CONFIG_VFP`, `CONFIG_ARM_MPU`, `MULTI_DABORT`, `MULTI_CPU`, and `CONFIG_ARM_CPU_SUSPEND`. There is no runtime behavior beyond printing build-time metadata.

## Dependencies
Depends on ARM kernel headers that define core task, exception, cache, suspend, MPU, and kexec structures. Also includes local `signal.h` and vDSO datapage definitions.

## Integration Points
The generated constants back assembly in entry, suspend, VFP, iWMMXt, cache, and kexec paths. Fields like `S_R*`, `TI_*`, and `KEXEC_*` are directly referenced by `.S` files in this directory.

## Risks
Any struct layout drift not reflected here breaks low-level assembly silently. Conditional emission means config mismatches can produce missing or stale symbols.

## Test/Build Signals
This file is a build helper, not runtime code. Successful kernel generation of `asm-offsets.h` is the main signal; compile-time `#error` rejects APCS-26 targets.
