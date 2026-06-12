# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-cec.c

## Purpose
`vivid-cec.c` implements HDMI CEC emulation for vivid. It allocates CEC adapters for HDMI inputs/outputs, emulates a shared CEC bus with arbitration and signal-free timing, routes messages between connected vivid instances, and provides a small received-message handler for testable CEC behavior.

## Important APIs/Data Structures
`struct xfer_on_bus` is a temporary bus-transfer state containing an adapter pointer and transmit status. Persistent transfer state is stored in `struct vivid_dev::xfers`, where each `struct vivid_cec_xfer` contains an adapter, message bytes, length, and required signal-free time.

Important functions are `find_dest_adap()`, `xfer_ready()`, `adjust_sfts()`, `vivid_cec_bus_thread()`, `vivid_cec_adap_transmit()`, `vivid_received()`, and `vivid_cec_alloc_adap()`. The CEC adapter operations are collected in `vivid_cec_adap_ops`.

## Control Flow
Transmit requests enter through `vivid_cec_adap_transmit()`, which identifies the receiving vivid device, stores the message under `cec_xfers_slock`, computes the signal-free time requirement, and wakes the CEC thread. `vivid_cec_bus_thread()` waits until a transfer is ready, moves ready messages onto the virtual bus, chooses the first transfer as the arbitration winner, marks simultaneous later transfers as arbitration-lost, checks whether the destination exists, sleeps to approximate CEC wire timing, reports transmit completion, and delivers successful messages to the receive adapter and connected HDMI output adapters.

`vivid_received()` handles selected incoming messages: it updates the OSD string for `CEC_MSG_SET_OSD_STRING` on sinks and implements a vendor-command-with-ID reply behavior for testing reply/vendor-ID semantics. Other messages return `-ENOMSG`.

## Dependencies
The file depends on the Linux CEC framework, kernel sleeps/timing, vivid shared state from `vivid-core.h`, and the adapter allocation declaration in `vivid-cec.h`. It is built only when CEC support is selected.

## Integration Points
`vivid-core.c` allocates adapters with `vivid_cec_alloc_adap()`, registers them during device-node creation, starts `vivid_cec_bus_thread()` when CEC is present, and unregisters adapters/stops the thread during cleanup. The bus routing uses global HDMI connected-output menu mappings from vivid core/control state.

## Risks
The virtual bus is timing-sensitive and uses simplified arbitration, so it is useful for testing but not a full electrical CEC model. Transfer slots are indexed by initiator address, so repeated messages from the same initiator overwrite pending state. Routing depends on connected-output menu state and configured adapters; stale mappings can cause unexpected NACKs or deliveries.

## Test/Build Signals
Build signals include successful compilation with `CONFIG_VIDEO_VIVID_CEC=y`. Runtime signals include registered `cec` adapters for HDMI inputs/outputs, successful CEC message delivery between connected vivid endpoints, arbitration-lost status for simultaneous senders, NACK for missing destinations, and OSD/vendor-command behavior from `vivid_received()`.
