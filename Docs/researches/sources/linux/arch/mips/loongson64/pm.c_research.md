# Research: sources/linux/arch/mips/loongson64/pm.c

## Purpose
- Registers LEFI-backed suspend-to-memory support for Loongson64 systems.

## Important APIs/Data Structures
- `lefi_pm_enter()` marks suspend/resume as firmware-driven and calls the assembly helper `loongson_lefi_sleep()` with `loongson_sysconf.suspend_addr`.
- `lefi_pm_valid_state()` only accepts `PM_SUSPEND_MEM` when firmware provided a suspend entry point.

## Control Flow
- At init time the file installs `lefi_pm_ops` only for LEFI boots; actual entry is a narrow `PM_SUSPEND_MEM` path and all other states are rejected.

## Dependencies
- Depends on firmware state set in `env.c` and the low-level resume trampoline in `sleeper.S`.

## Integration Points
- This is the Loongson64 suspend front-end that hands control to firmware rather than open-coding wait loops like the 2EF port.

## Risks
- If firmware suspend entry is absent or buggy, the kernel has no fallback path; resume correctness also depends on the assembly save/restore helper.

## Test/Build Signals
- Built under `CONFIG_SUSPEND`; runtime confirmation is successful suspend-to-RAM and resume on LEFI-based machines only.
