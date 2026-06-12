# Research: sources/linux/drivers/hid/intel-ish-hid/ipc/pci-ish.c

## Purpose
This file is the PCI glue driver for Intel Integrated Sensor Hub hardware. It binds supported PCI IDs, maps BAR resources, initializes the ISHTP IPC device, registers interrupts, handles power management, exposes firmware version sysfs attributes, and advertises firmware files.

## Important APIs/Data Structures
- `ish_pci_tbl` lists supported Intel ISH PCI IDs and associates newer platforms with firmware generation data.
- `ishtp_driver_data` maps driver-data indices to firmware generation strings used for firmware sysfs visibility.
- `ish_probe()`, `ish_remove()`, and `ish_shutdown()` implement PCI lifecycle.
- PM callbacks are `ish_suspend()`, `ish_resume()`, `ish_freeze()`, and async `ish_resume_handler()`.
- Sysfs attributes `firmware/base_version` and `firmware/project_version` expose version fields from `struct ishtp_device`.
- `ish_event_tracer()` connects driver logs to `trace_ishtp_dump`.

## Control Flow
Probe rejects invalid platform IDs, enables the PCI device with managed APIs, enables bus mastering, maps BAR0, allocates and initializes the ISHTP hardware device, records firmware generation data, allocates one IRQ vector, requests the IRQ, initializes suspend/resume wait queues, enables wakeup on selected platforms, and starts hardware plus ISHTP protocol via `ish_init()`.

Suspend either sends an ISHTP suspend message for D0i3-capable paths and waits briefly for acknowledgement, or disables DMA before D3. Resume marks the device resuming, optionally notifies clients of reset, queues async resume work, and either sends resume/host-ready flow or fully reinitializes ISH depending on firmware/device state. Remove tears down bus clients and disables the device.

## Dependencies
- Linux PCI, ACPI, PM/suspend, IRQ, workqueue, module, and tracepoint APIs.
- Trace events from `trace/events/intel_ish.h`.
- ISHTP device internals and hardware entry points from `ishtp-dev.h` and `hw-ish.h`.
- Firmware filenames under `intel/ish/ish_*.bin`.

## Integration Points
- Owns binding between PCI hardware and the `ipc.c` hardware ops.
- Starts ISHTP bus enumeration through `ishtp_start()` after hardware startup.
- Calls `ishtp_bus_remove_all_clients()` and `ish_device_disable()` on removal.
- Exposes firmware version fields populated by ISHTP/HBM negotiation or loader flows.
- Provides the trace callback consumed by ISHTP HID client tracing.

## Risks
- Suspend/resume state is asynchronous and uses a global `ish_resume_device`, which is sensitive to concurrent devices.
- D0i3 decisions depend on platform firmware suspend/resume policy and firmware status bits.
- If suspend acknowledgement does not arrive, DMA is disabled and resume must recover by reinitialization.
- Sysfs firmware attributes are hidden unless firmware generation data exists; new PCI IDs need correct driver data.
- Invalid platform exclusion via `pci_dev_present()` can block probe globally when matching devices exist.

## Test/Build Signals
- Builds into `intel-ish-ipc.o`; PCI modaliases are generated from `ish_pci_tbl`.
- `MODULE_FIRMWARE()` advertises generation-specific and wildcard ISH firmware paths.
- Runtime logs identify PCI enable, region mapping, IRQ request, hardware start, and ISHTP protocol init failures.
- PM validation requires suspend/resume, D0i3, D3, and wake-capable platform testing.
