# Research: sources/linux/drivers/hid/intel-ish-hid/ishtp-hid-client.c

## Purpose
This file implements the ISHTP client driver that talks to the ISH firmware HID service. It enumerates firmware-provided HID devices, retrieves descriptors, registers HID devices with the HID glue layer, routes input reports, and handles reset/suspend/resume for the HID service connection.

## Important APIs/Data Structures
- `hid_ishtp_id_table` binds the HID service GUID.
- Ring sizes are `HID_CL_RX_RING_SIZE` and `HID_CL_TX_RING_SIZE`.
- `process_recv()` parses host interface messages and dispatches enumeration responses, descriptor responses, feature/input report responses, and published input reports.
- `hid_ishtp_set_feature()` and `hid_ishtp_get_report()` are called by the HID LL glue to send feature/input requests.
- `hid_ishtp_cl_init()` establishes the ISHTP connection, registers an event callback, enumerates devices, retrieves descriptors, and registers HID devices.
- `hid_ishtp_cl_driver` registers the ISHTP client driver with probe/remove/reset and PM callbacks.

## Control Flow
Probe allocates per-client state and an ISHTP client, links them through driver data, initializes wait queues and reset/resume work, obtains the trace callback, and calls `hid_ishtp_cl_init()`. Initialization connects to firmware, registers `ish_cl_event_cb()`, sends `HOSTIF_DM_ENUM_DEVICES`, then for each device retrieves HID and report descriptors and calls `ishtp_hid_probe()` unless this is a reset reinitialization.

RX events drain all in-process receive buffers, call `process_recv()`, and recycle buffers. `process_recv()` validates message bounds and command type, updates completion flags for init-time requests, wakes init waiters, copies raw GET responses or injects HID input reports, handles aggregated report lists, and resets hardware on malformed packets. Suspend marks the link suspended; resume queues work that waits for IPC resume and wakes blocked HID requests when connected. Reset destroys and retries the connection up to three times.

## Dependencies
- Linux module, HID, scheduler/waitqueue APIs, and ISHTP client interface.
- Shared protocol definitions in `ishtp-hid.h`.
- ISHTP bus/client APIs for connection establishment, send, RX buffer retrieval, queue recycling, reset, device references, and PM callbacks.
- HID registration is delegated to `ishtp-hid.c`.

## Integration Points
- Connects ISHTP bus devices to HID core by collecting descriptors and invoking `ishtp_hid_probe()`.
- Receives HID LL GET/SET requests from `ishtp-hid.c`.
- Calls `ish_hw_reset()` on serious protocol corruption.
- Uses bus reset callbacks to reestablish firmware client connection after ISH reset.
- Uses trace callback from the PCI/ISHTP device for optional trace logging.

## Risks
- Incoming message parsing handles variable-length and aggregated reports; pointer arithmetic and length validation are critical.
- Malformed firmware packets trigger hardware reset, so false positives can cause disruptive resets.
- Reset reinitialization skips HID re-registration and assumes existing HID devices remain valid.
- Suspend state blocks HID requests until resume wait completes; timeout returns `-EIO`.
- Some bounds checks log errors but continue parsing where data length permits, so robustness depends on later checks.

## Test/Build Signals
- Builds into `intel-ishtp-hid.o` and registers via `late_initcall()`.
- Runtime logs cover enumeration timeout, descriptor timeout/allocation failure, client connection failure, malformed packets, reset retries, and resume timeout.
- Successful path logs enumerated HID device count and results in HID devices registered through HID core.
