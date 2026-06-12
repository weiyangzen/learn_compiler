# Research: sources/linux/drivers/hid/hid-rmi.c

## Purpose
This file implements a HID transport for Synaptics RMI4 devices. It discovers RMI-capable HID reports, translates RMI register reads/writes into HID report traffic, forwards attention reports into the RMI core through an IRQ domain, and falls back to normal HID input if the RMI report set is absent.

## Important APIs/Data Structures
`struct rmi_data` is the driver state: page lock/current page, `struct rmi_transport_dev`, wait queue, read/write report buffers, report sizes, flags, reset work, device flags, and IRQ-domain data. Report IDs include `RMI_WRITE_REPORT_ID`, `RMI_READ_ADDR_REPORT_ID`, `RMI_READ_DATA_REPORT_ID`, `RMI_ATTN_REPORT_ID`, and `RMI_SET_RMI_MODE_REPORT_ID`. Transport operations are `rmi_hid_read_block()`, `rmi_hid_write_block()`, and `rmi_hid_reset()`.

## Control Flow
`rmi_probe()` allocates state, disables init reports/input sync quirks, parses the descriptor, validates RMI-specific feature/input/output report IDs, allocates combined report buffers, creates an IRQ domain, fills RMI platform data, and starts HID hardware. `rmi_input_configured()` opens the HID device, starts device I/O, switches to attention-report mode, selects page zero, registers the RMI transport, and marks the device started. Raw events dispatch read-data reports to the wait queue and attention reports to `rmi_set_attn_data()` plus `generic_handle_irq()`. Generic mouse/pointer reports schedule reset work to restore RMI attention mode.

## Dependencies
The driver depends on HID core, input and multitouch headers, RMI core APIs, PM helpers, IRQ domains, wait queues, workqueues, and IDs from `hid-ids.h`.

## Integration Points
It registers as a HID driver and as an RMI transport provider. HID input hooks suppress generic HID mappings for RMI devices except physical buttons on flagged hardware. Suspend/resume delegates to the RMI driver and reopens HID temporarily to restore mode.

## Risks
Read-block logic relies on report ordering and timeouts; stale `RMI_READ_DATA_PENDING` state or short reports could corrupt reads. Page selection is serialized by `page_mutex`, but all callers must respect that lock. Device flags change transport semantics, especially output reports sent via `SET_REPORT`.

## Test/Build Signals
Build must cover HID, RMI, IRQ-domain, and PM symbols. Runtime signals include successful RMI transport registration, touchpad input through RMI core, no generic duplicate input, resume recovery, and fallback behavior on non-RMI matched devices.
