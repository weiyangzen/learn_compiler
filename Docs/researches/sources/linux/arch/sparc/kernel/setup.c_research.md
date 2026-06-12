# Research: sources/linux/arch/sparc/kernel/setup.c

## Purpose
This small file exposes SPARC-specific kernel sysctls. It is the policy/configuration bridge for reboot command strings, Stop-A handling, serial-console poweroff policy, and on sparc64 the TSB ratio tuning knob.

## Important APIs/Data Structures
- `sparc_sysctl_table[]`: array of `struct ctl_table` entries.
- `init_sparc_sysctls()`: registration function wired up with `arch_initcall`.
- Referenced globals: `reboot_command`, `stop_a_enabled`, `scons_pwroff`, and optionally `sysctl_tsb_ratio`.

## Control Flow
There is one path: during arch init, `init_sparc_sysctls()` calls `register_sysctl_init("kernel", sparc_sysctl_table)`. The table exposes string and integer proc handlers for SPARC-specific runtime knobs under `/proc/sys/kernel`.

## Dependencies
- Generic sysctl infrastructure.
- Variables defined in `setup_32.c`, `setup_64.c`, and reboot/poweroff code.
- `CONFIG_SPARC64` for the optional `tsb-ratio` sysctl.

## Integration Points
Userspace policy changes made through `/proc/sys/kernel/reboot-cmd`, `/proc/sys/kernel/stop-a`, and `/proc/sys/kernel/scons-poweroff` directly affect logic in `reboot.c`, `setup_32.c`, and `setup_64.c`. On sparc64, the TSB ratio control ties into MMU tuning elsewhere in the architecture code.

## Risks
The file itself is simple, but it exposes high-impact runtime knobs. Mis-setting `stop-a` can disable firmware break handling, and poweroff or reboot command changes affect machine-control behavior system-wide. Because this file is just the sysctl surface, bugs tend to be policy exposure bugs rather than algorithmic bugs.

## Test/Build Signals
The primary build signal is `arch_initcall(init_sparc_sysctls)`. Runtime signals are the presence of the SPARC sysctls in `/proc/sys/kernel` and observable behavior changes when those values are modified.
