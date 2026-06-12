# Research: sources/linux/drivers/net/ethernet/marvell/prestera/prestera_pci.c

## Purpose

This file is the PCI transport and firmware loader for the Prestera switch driver. It maps PCI BARs, loads the Prestera firmware image through loader registers, initializes firmware command/event queues, implements the `send_req()` mailbox transport used by `prestera_hw.c`, handles MSI interrupts, and registers/unregisters the core Prestera device.

## Important APIs and Data Structures

- `struct prestera_fw` owns firmware state, PCI device pointer, embedded `struct prestera_device`, loader registers/ring buffer, command queues, event queues, event work, and event message buffer.
- Loader ABI structures and macros include `struct prestera_fw_header`, `struct prestera_ldr_regs`, loader ready/status/control registers, and loader status bits.
- Runtime firmware ABI structures include `struct prestera_fw_regs`, `struct prestera_fw_cmdq_regs`, and `struct prestera_fw_evtq_regs`.
- `prestera_fw_send_req()` is assigned to `fw->dev.send_req` and serializes command queue access.
- `prestera_fw_init()` loads firmware, waits for readiness, discovers command/event queue layout, allocates event buffer, and prepares queues.
- `prestera_pci_probe()` maps device resources, initializes firmware, IRQs, workqueue, and calls `prestera_device_register()`.
- `prestera_pci_remove()` unregisters the Prestera device and releases IRQ/workqueue/firmware resources.

## Control Flow

PCI probe enables the device, requests PCI regions, sets a 30-bit DMA mask, maps BAR2 and optionally BAR4 or split BAR2 depending on device ID, enables bus mastering, allocates `struct prestera_fw`, fills the embedded device register pointers, and calls `prestera_fw_init()`.

Firmware init assigns `send_req`, treats control registers as loader registers, loads firmware through `prestera_fw_load()`, waits for `PRESTERA_FW_READY_MAGIC`, reads command and event buffer offsets/counts, initializes per-command-queue mutexes and addresses, allocates a reusable event message buffer, and records event queue addresses/lengths.

Firmware loading waits for loader ready magic, discovers the loader ring buffer, requests the preferred firmware image with fallback to a previous version, validates header magic and supported version, writes image size and start flag, streams image data into the loader ring in 1024-byte blocks, and waits for loader completion or error status.

Command send waits for the previous reply to clear, writes request length and request data into the command queue buffer, sets the request-sent flag, waits for reply-sent, validates response size, copies response bytes out of the queue buffer, then acknowledges reply received. The public `send_req` wrapper locks the selected queue mutex.

Interrupt handling clears RX packet status and calls `dev.recv_pkt()` when set, then queues event work. Event work disables firmware event delivery, drains all event queues by reading message length and payload, calls `dev.recv_msg()` for each message, and re-enables event delivery.

After firmware and IRQ setup, probe calls `prestera_device_register()` to initialize the core switch. Remove performs the reverse.

## Dependencies

The file depends on Linux PCI, firmware loading, MMIO, circular buffer, workqueue, interrupt, polling, DMA mask, and module APIs. Its only local Prestera include is `prestera.h`, which supplies `struct prestera_device`, firmware revision structures, and core registration functions.

## Integration Points

- Provides `struct prestera_device` to `prestera_main.c` through `prestera_device_register()`.
- Provides the `send_req` transport consumed by every firmware command wrapper in `prestera_hw.c`.
- Delivers firmware events and RX packet notifications through callbacks installed by `prestera_hw_switch_init()`.
- Firmware file naming and supported versions determine which image the driver will request.
- PCI device ID table binds supported Marvell Prestera devices to this driver.

## Risks

- Firmware image loading is version-sensitive and depends on files under the expected `mrvl/prestera/` names. Missing latest firmware falls back to 4.0 only after a warning.
- Command/event queue counts are read from firmware; there is no explicit clamp against `PRESTERA_CMD_QNUM_MAX` or `PRESTERA_EVT_QNUM_MAX` before loops.
- Loader send writes `*(u32 *)(buf + i)` into MMIO, which assumes firmware image data alignment and little-endian host interpretation are acceptable.
- Event queue reader reads payload in 32-bit units and returns a word count, not byte count; callers ignore the return value.
- Event work disables events while draining queues; long event bursts can delay new event delivery.
- Probe resource unwind is complex; changes must preserve reverse cleanup after partial initialization.

## Test and Build Signals

- Build signal is successful PCI module compilation and `MODULE_DEVICE_TABLE` generation.
- Probe tests should validate device enable, BAR mapping choices for BAR2-split versus BAR4 devices, firmware load, ready wait, command/event queue discovery, IRQ allocation, and core switch registration.
- Firmware tests should cover missing latest firmware fallback, invalid header magic, unsupported version, loader timeout, invalid image, and loader no-memory status.
- Mailbox tests should cover command timeout, response too large, and concurrent command serialization.
- Interrupt/event tests should verify RX packet callback and firmware event callback delivery.
