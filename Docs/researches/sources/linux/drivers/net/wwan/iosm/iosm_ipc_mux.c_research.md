# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_mux.c

## Purpose
This file manages IOSM IP MUX lifecycle and session state. It creates the shared WWAN MUX channel, opens/closes logical IP sessions, allocates uplink aggregation buffers, and deinitializes MUX resources.

## Important APIs/Data Structures
Exports are `ipc_mux_init`, `ipc_mux_deinit`, `ipc_mux_check_n_restart_tx`, `ipc_mux_get_max_sessions`, `ipc_mux_get_active_protocol`, `ipc_mux_open_session`, and `ipc_mux_close_session`. It manages `struct iosm_mux`, `struct mux_session`, and the UL ADB free list defined in the header.

## Control Flow
Opening a session schedules a MUX event. If inactive, the MUX channel is allocated/opened through IMEM and moved active; then an open-session command is sent through the codec and the session state is initialized. Closing a session sends close-session, resets flow-control state, frees queued packets, and closes the channel when no sessions remain. Initialization allocates protocol-specific ADB/QLT resources; deinit stops net TX, closes active channel/session state, frees ADB SKBs and QLT memory.

## Dependencies
It depends on `iosm_ipc_mux_codec.h`, IMEM channel APIs, PCIe SKB allocation/free, WWAN flow control hooks, and MUX protocol/capability selection supplied by IMEM/MMIO.

## Integration Points
WWAN open/close calls enter here through IMEM ops. IMEM run-state setup creates the MUX instance, and IMEM IRQ processing invokes MUX encode/decode functions from the codec.

## Risks
Session IDs are bounded by `IPC_MEM_MUX_IP_SESSION_ENTRIES`; invalid or repeated opens can corrupt state. Deinit assumes initialized resources and must coordinate with netdev flow control and active channel closure.

## Test/Build Signals
Signals include successful MUX channel open, open-session response success, netdev TX flow control toggles, session count reaching zero on close, and clean ADB free-list cleanup.
