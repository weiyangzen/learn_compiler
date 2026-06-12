# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_port.c

## Purpose
This file registers IOSM control channels as WWAN ports and connects WWAN port operations to IMEM control-channel open, close, and transmit.

## Important APIs/Data Structures
Exports are `ipc_port_init` and `ipc_port_deinit`. Internal WWAN port ops are `ipc_port_ctrl_start`, `ipc_port_ctrl_stop`, and `ipc_port_ctrl_tx`. The main state is `struct iosm_cdev`, which stores WWAN port, IMEM, PCIe, channel, port type, and channel ID.

## Control Flow
Initialization allocates a port object from channel config and calls `wwan_create_port` with control ops. Starting a port opens the configured IMEM control channel. TX delegates the SKB to `ipc_imem_sys_cdev_write`. Stopping closes the IMEM port channel. Deinit iterates all possible control slots, removes WWAN ports, and frees objects.

## Dependencies
It depends on WWAN subsystem APIs, IOSM channel config, IMEM ops, and port header definitions.

## Integration Points
IMEM run-state worker creates ports for configured control channels after modem RUNNING. IMEM DL processing delivers control SKBs back to `wwan_port_rx` using the stored `iosm_port`.

## Risks
`ipc_port_init` does not check `wwan_create_port` failure before returning the allocated object, so callers must tolerate a NULL `iosm_port` only if upstream APIs allow it. Port stop assumes a valid channel from start.

## Test/Build Signals
Signals include WWAN control ports appearing, start opening channels, TX completing through IMEM, RX reaching WWAN core, and deinit removing all registered ports.
