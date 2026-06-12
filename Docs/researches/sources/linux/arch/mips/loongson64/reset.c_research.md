# Research: sources/linux/arch/mips/loongson64/reset.c

## Purpose
- Installs firmware restart/poweroff handlers and supports kexec/kdump argument preparation on Loongson64.

## Important APIs/Data Structures
- `firmware_restart()` and `firmware_poweroff()` call firmware function pointers stored in `loongson_sysconf`.
- `loongson_kexec_prepare()`, `loongson_kexec_shutdown()`, and `loongson_crash_shutdown()` build PMON-style argv/envp pages and wire the MIPS machine kexec hooks.

## Control Flow
- The init path registers sys-off handlers when firmware entry points exist, allocates argument/environment buffers under `CONFIG_KEXEC_CORE`, and updates machine kexec callbacks; kexec preparation scans segments for a `kexec` command line and splits it into argv pointers.

## Dependencies
- Depends on firmware addresses from `env.c`, sys-off registration, CPU hotplug helpers for SMP kexec, and MIPS machine reboot hooks.

## Integration Points
- Bridges Linux restart, poweroff, kexec, and crash shutdown flows into LEFI/firmware conventions expected by Loongson systems.

## Risks
- Argument-page layout and firmware address assumptions are strict; mistakes here can produce reboot loops or failed crash kernels only at the worst possible time.

## Test/Build Signals
- Good signals are successful restart/poweroff plus verified kexec/kdump handoff on systems with the feature enabled.
