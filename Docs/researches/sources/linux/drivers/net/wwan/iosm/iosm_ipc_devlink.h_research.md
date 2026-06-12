# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_devlink.h

## Purpose
This header defines the IOSM devlink-facing state used for modem flashing and coredump collection. It is the contract between devlink support, flash helpers, IMEM channel operations, and PCIe state.

## Important APIs/Data Structures
Key exported APIs are `ipc_devlink_init`, `ipc_devlink_deinit`, and `ipc_devlink_send_cmd`. `struct iosm_devlink` owns the devlink context, PCIe/device references, flash parameters, EBL response state, coredump file metadata, and devlink regions. `struct iosm_devlink_sio` wraps a reserved control channel plus an RX skb queue and completion for blocking reads. `struct iosm_devlink_image` describes the firmware image header consumed by flash code.

## Control Flow
Initialization creates a devlink object tied to `iosm_imem`. Flash/coredump users open the devlink SIO channel, exchange RPSI/EBL commands, then close/deinitialize the devlink state when runtime setup or cleanup proceeds.

## Dependencies
The header includes Linux devlink plus IOSM IMEM, IMEM ops, and PCIe headers. It shares command constants with flash and coredump logic.

## Integration Points
`iosm_ipc_flash.c` uses image and EBL fields, while `iosm_ipc_imem_ops.c` uses `devlink_sio` for blocking channel I/O. Devlink regions expose modem coredump files.

## Risks
The packed image header and fixed sizes are ABI-like. Mismatched firmware headers, wrong endian handling, or stale coredump size constants can break flashing or region snapshots.

## Test/Build Signals
Build coverage should catch structure/API drift. Runtime signals are successful devlink registration, PSI/EBL command exchange, flash status notifications, and coredump region creation.
