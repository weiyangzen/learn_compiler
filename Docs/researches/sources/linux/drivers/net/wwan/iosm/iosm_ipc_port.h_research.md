# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_port.h

## Purpose
This header defines the IOSM WWAN control-port object and declares port init/deinit helpers.

## Important APIs/Data Structures
`struct iosm_cdev` stores the `wwan_port`, IMEM pointer, device pointer, PCIe pointer, WWAN port type, active IMEM channel, and logical channel ID. APIs are `ipc_port_init` and `ipc_port_deinit`.

## Control Flow
IMEM runtime setup calls `ipc_port_init` for each configured control port. Later, port operations use the stored IMEM and channel identifiers to open/close/write. Cleanup calls `ipc_port_deinit` with the port array.

## Dependencies
It includes Linux WWAN API and IMEM ops. It references `struct ipc_chnl_cfg`, `struct iosm_imem`, `struct iosm_pcie`, and `struct ipc_mem_channel` through included declarations.

## Integration Points
Consumed by IMEM run-state worker, IMEM DL routing, and port implementation. It is the bridge object between kernel WWAN ports and IOSM channels.

## Risks
The object is per-control-channel and lifetime is tied to IMEM runtime state. Stale `channel` pointers after close or cleanup would affect port TX/stop paths.

## Test/Build Signals
Build signals catch WWAN type/API drift. Runtime signals are created WWAN ports, valid channel assignment after start, and complete removal on IMEM cleanup.
