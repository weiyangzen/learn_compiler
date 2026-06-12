# Research: sources/linux/drivers/usb/mtu3/mtu3_debugfs.c

## Purpose
This file implements MTU3 debugfs diagnostics and manual controls. It exposes register dumps, endpoint/QMU state, probe registers, link state, endpoint usage, manual role switching, and VBUS control.

## Important APIs and Data Structures
Static `debugfs_reg32` arrays describe IPPC, device, CSR, and probe registers. `struct mtu3_file_map` drives endpoint seq-file creation. Public functions are `ssusb_debugfs_create_root()`, `ssusb_debugfs_remove_root()`, `ssusb_dev_debugfs_init()`, and `ssusb_dr_debugfs_init()`.

## Control Flow
The platform probe creates a per-device root. Gadget init calls device debugfs setup, which creates register sets, per-endpoint directories, probe files, link-state, and ep-used files. Manual dual-role init creates `mode` and `vbus` files. Read handlers snapshot state under `mtu->lock`; write handlers parse small strings or integers and call role/VBUS/register helpers.

## Dependencies
The file depends on debugfs, seq_file, user-copy helpers, MTU3 register definitions, endpoint/QMU structures, role-switch helpers, and regulator state.

## Integration Points
Debugfs root lifetime is controlled by `mtu3_plat.c`. Endpoint and QMU debug files inspect state initialized by `mtu3_core.c` and `mtu3_gadget.c`. Manual role/VBUS files call into `mtu3_dr.c`.

## Risks
Writable probe and role/VBUS files can directly modify hardware behavior, so they must remain privileged debug interfaces. Several read paths hold `mtu->lock` while formatting potentially large QMU GPD output, which is acceptable for diagnostics but not a fast path.

## Test and Build Signals
Runtime signals include a debugfs directory under the USB debug root named after the device, readable register sets, per-endpoint `ep-info`, `fifo`, `qmu-ring`, and `qmu-gpd` files, writable probe registers, and functional manual `mode`/`vbus` files when enabled.
