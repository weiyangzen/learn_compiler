# Research: sources/linux/drivers/hsi/clients/ssi_protocol.c

## Purpose
This file implements the SSI McSAAB protocol as an HSI client driver and exposes it as a Phonet network interface. It translates Phonet `sk_buff` traffic into HSI command/data messages, runs the modem boot and wake-line handshake, and handles reset/error recovery for an SSI-connected cellular modem.

## Important APIs/Data Structures
- `struct ssi_protocol` is the central per-client state: main/send/receive state machines, watchdog timers, keep-alive timer, Phonet `net_device`, HSI client pointer, TX and command queues, command/data HSI channel IDs, and an atomic wake-line use count for slave users.
- Command encoding macros (`SSIP_COMMAND`, `SSIP_CMD`, `SSIP_START_TRANS_CMD`, `SSIP_READY_CMD`, `SSIP_SWBREAK_CMD`) define the 32-bit control protocol.
- State enums split behavior into main (`INIT`, `HANDSHAKE`, `ACTIVE`), send (`SEND_IDLE`, `WAIT4READY`, `SEND_READY`, `SENDING`, `SENDING_SWBREAK`), and receive (`RECV_IDLE`, `RECV_READY`, `RECEIVING`) machines.
- Exported helpers `ssip_slave_get_master()`, `ssip_slave_start_tx()`, `ssip_slave_stop_tx()`, `ssip_slave_running()`, and `ssip_reset_event()` support sibling/slave HSI clients sharing the same port.
- Netdev entry points are `ssip_pn_open()`, `ssip_pn_stop()`, and `ssip_pn_xmit()`.

## Control Flow
- Module init registers an HSI client driver named `ssi-protocol`; probe allocates `struct ssi_protocol`, initializes timers/queues/work, resolves `mcsaab-control` and `mcsaab-data` HSI channel IDs, preallocates command messages, allocates a Phonet netdev, and registers it.
- Opening the netdev claims the HSI port in shared mode, registers the port event callback, configures the HSI port, enables the temporary wake-line test, moves to `HANDSHAKE`, sends `BOOTINFO_REQ`, and posts a command read.
- Port wake events drive RX state. `HSI_EVENT_START_RX` sends `READY` when active; `HSI_EVENT_STOP_RX` moves receive state back to idle.
- Incoming command completions immediately repost the command read, then dispatch by command ID: boot info request/response, wake-test result, start transfer, ready, or ignored software break.
- TX packets are validated as Phonet, padded to 32-bit frame size, converted to HSI data messages, queued, and either start wake signaling (`WAIT4READY`) or schedule deferred transmit if the peer already granted `SEND_READY`.
- Data TX sends a `START_TRANS` command first, then the data message, then sends `SWBREAK` when the TX queue drains. Data RX allocates an skb sized by command frame count and completes into the network stack.
- Watchdog timers and HSI status errors call `ssip_error()`, which dumps state, resets queues/timers/HSI transfers, and restarts command reception.

## Dependencies
- Uses the HSI framework from `linux/hsi/hsi.h` for port claims, async reads/writes, setup, flush, start/stop TX, and channel-name lookup.
- Uses `linux/hsi/ssi_protocol.h` for the wake-test and slave-facing protocol declarations.
- Depends on the networking stack, Phonet headers and header ops, skbuff scatter-gather helpers, timers, workqueues, spinlocks, and netdev registration.
- Assumes an HSI client configuration with channel names `mcsaab-control` and `mcsaab-data`.

## Integration Points
- Binds to HSI devices with modalias/name `ssi-protocol`.
- Presents a Phonet interface named `phonet%d` using `ARPHRD_PHONET` and `ETH_P_PHONET` traffic.
- Receives wake-line events from the HSI controller via `hsi_register_port_event()`.
- Uses `ssi_waketest()` from the OMAP SSI controller path as a temporary modem wake-line workaround.
- Slave clients can locate and hold the master SSI protocol wake line through exported `ssip_slave_*` helpers.

## Risks
- The protocol is highly stateful and depends on strict command ordering; missed READY, START_TRANS ID mismatch, or watchdog timeout resets the full link.
- `ssip_claim_cmd()` uses `BUG_ON(list_empty())`, so command-buffer exhaustion is fatal rather than recoverable.
- `ssip_rxcmd_complete()` reposts the command read before dispatching the current command, so callbacks must tolerate reentrancy and shared command-message lifetime.
- Phonet length-field byte swapping mutates skb data in place and assumes modem endianness matches the host except for that field.
- Wake-test handling is explicitly marked as a temporary hack and couples this client to controller-specific behavior.

## Test/Build Signals
- Built when the SSI protocol client object is selected elsewhere and the HSI bus is available; this file itself registers via `module_init(ssip_init)`.
- Probe failure signals include missing command/data channel IDs, command preallocation failure, netdev allocation failure, and netdev registration failure.
- Runtime validation signals are netdev carrier state changes, watchdog error logs, CMT online/offline logs, and HSI async message status callbacks.
