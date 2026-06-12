# Research: sources/linux/drivers/usb/mtu3/mtu3_debug.h

## Purpose
This header defines the MTU3 debugfs and tracing interfaces shared by the driver.

## Important APIs and Data Structures
`MTU3_DEBUGFS_NAME_LEN` bounds debugfs register set names. `struct mtu3_regset` wraps a named `debugfs_regset32`; `struct mtu3_file_map` maps a debugfs file name to a seq-file show callback. The header declares debugfs root/device/dual-role helpers and `mtu3_dbg_trace()`.

## Control Flow
When `CONFIG_DEBUG_FS` is enabled, debugfs functions are implemented in `mtu3_debugfs.c`; otherwise inline no-op stubs are used. When `CONFIG_TRACING` is enabled, `mtu3_dbg_trace()` is implemented by trace code; otherwise it is a no-op.

## Dependencies
The header depends on debugfs and seq-file types through included headers and on `struct ssusb_mtk` as a forward declaration.

## Integration Points
`mtu3_plat.c` creates/removes the debugfs root. `mtu3_core.c` initializes device debugfs after gadget setup. `mtu3_dr.c` and `mtu3_gadget_ep0.c` use trace/debug hooks for role and EP0 state diagnostics.

## Risks
Debugfs helpers are optional, so runtime diagnostics must not be required for functional behavior. Writable debugfs controls in the implementation can affect hardware state and should be treated as privileged diagnostics.

## Test and Build Signals
Build signals include no-op compilation when debugfs/tracing is disabled and symbol resolution when enabled. Runtime signals include a per-device debugfs root with register, endpoint, probe, role, and VBUS files when supported.
