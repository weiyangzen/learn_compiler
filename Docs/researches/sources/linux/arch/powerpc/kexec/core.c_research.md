# Research: sources/linux/arch/powerpc/kexec/core.c

## Purpose
This file provides PowerPC-generic kexec core support shared across 32-bit and 64-bit variants, including crash-kernel reservation/export logic, machine-kexec dispatch, and device-tree property setup for userspace and the next kernel.

## Important APIs/Data Structures
- `machine_kexec()` is the top-level no-return transition wrapper around `ppc_md.machine_kexec` or `default_machine_kexec`.
- Crash reservation helpers include `arch_reserve_crashkernel()`, `kdump_cma_reserve()`, and `overlaps_crashkernel()`.
- Device-tree exported properties include `linux,crashkernel-base`, `linux,crashkernel-size`, `linux,memory-limit`, and `linux,kernel-end`.
- `kexec_setup()` populates `/chosen` properties at late init.

## Control Flow
For ordinary kexec, `machine_kexec()` disables ftrace safely, dispatches to the platform-specific or default machine implementation, and falls back to `machine_restart()` if control somehow returns. During boot, crash-kernel parsing calculates and reserves the crash region, then `kexec_setup()` publishes address information under `/chosen` for user-space tools and later kernels.

## Dependencies
- Generic kexec core, memblock/crashkernel parsing, OF/device-tree property APIs, firmware/platform hooks, and ftrace save/restore helpers.
- Architecture symbols like `_stext` and `_end`.

## Integration Points
- Shared by both `core_32.c` and `core_64.c`.
- Supplies userspace-visible device-tree metadata consumed by kexec-tools and crash-kernel loading flows.

## Risks
- Reservation overlap checks must be exact; mistakes can reserve over the running kernel or omit required crash memory.
- The file is on the reboot path, so allocations or failure handling inside `machine_kexec()` are intentionally minimized.

## Test/Build Signals
- `late_initcall(kexec_setup)` is a build/runtime hook.
- Validation involves boot logs for reservation parsing, correct `/chosen` properties, and successful handoff into arch-specific kexec execution.
