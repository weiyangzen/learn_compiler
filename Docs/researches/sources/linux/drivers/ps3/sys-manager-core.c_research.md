# Research: sources/linux/drivers/ps3/sys-manager-core.c

## Purpose
`sys-manager-core.c` provides statically linked PS3 system-manager power control entry points while allowing the actual sys-manager module to bind callbacks later. It is the minimal bridge used by architecture power-off/restart paths.

## Important APIs/Data Structures
- Static `struct ps3_sys_manager_ops ps3_sys_manager_ops` stores the registered device and optional `power_off`/`restart` callbacks.
- `ps3_sys_manager_register_ops()` copies a caller-supplied ops table and is exported GPL-only.
- `ps3_sys_manager_power_off()`, `ps3_sys_manager_restart()`, and `ps3_sys_manager_halt()` are noreturn power-control endpoints.

## Control Flow
The sys-manager driver calls `ps3_sys_manager_register_ops()` from probe/remove-style paths with a valid ops table and device pointer. Power-off and restart first call the registered callback if present, then always fall through to `ps3_sys_manager_halt()`. Halt prints an emergency message, disables local interrupts, and loops forever in `lv1_pause(1)`.

## Dependencies
This file depends on `asm/ps3.h` for `struct ps3_sys_manager_ops`, `asm/lv1call.h` for `lv1_pause()`, Linux export and kernel logging infrastructure, and architecture code that invokes these noreturn hooks.

## Integration Points
The companion PS3 sys-manager module late-binds its platform-specific operations here. Architecture shutdown/reboot code can link against this core without depending on the loadable driver implementation.

## Risks
Registration uses `BUG_ON()` for invalid ops/dev, so bad callers panic the kernel. The stored ops table is global and has no locking; it assumes registration is serialized and callbacks remain valid until replaced. If no callback is registered, power-off/restart degrade to a halted system rather than actual power control.

## Test/Build Signals
Build signals are symbol resolution for `struct ps3_sys_manager_ops` and exported registration. Runtime signals are that registered callbacks run before the emergency halt path on poweroff/restart, and that halt reliably stops execution with interrupts disabled.
