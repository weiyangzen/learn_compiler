# Research: sources/linux/drivers/cxl/pci.c

## Purpose

This file is the PCI transport and manageability driver for CXL Type-3 memory devices. It discovers register blocks, implements mailbox send/receive semantics, configures event delivery and PMU instances, creates the `cxl_memdev`, and owns PCI error-handling integration for these devices.

## Important APIs/Data Structures

- Mailbox transport centers on `__cxl_pci_mbox_send_cmd()`, `cxl_pci_mbox_send()`, `cxl_pci_mbox_wait_for_doorbell()`, and the threaded interrupt helper `cxl_pci_mbox_irq()`.
- Event plumbing uses `cxl_mem_alloc_event_buf()`, `cxl_event_get_int_policy()`, `cxl_event_config_msgnums()`, `cxl_event_irqsetup()`, and `cxl_event_config()`.
- Probe and recovery flow live in `cxl_pci_probe()`, `cxl_slot_reset()`, `cxl_error_resume()`, and `cxl_reset_done()`.
- `struct pci_driver cxl_pci_driver`, `struct pci_error_handlers cxl_error_handlers`, and the `cxl_mem_pci_tbl` class-code match table define binding and recovery.

## Control Flow

- `cxl_pci_probe()` enables the PCI device, creates `struct cxl_memdev_state`, maps memdev and component registers, initializes mailbox transport, waits for media readiness, allocates IRQ vectors, and enumerates supported commands.
- After basic mailbox setup it timestamps the device, initializes poison state, identifies capacities and DPA layout, creates the `cxl_memdev`, and attaches optional firmware-upload, sanitize-notifier, and FWCTL support.
- It then enumerates PMU register blocks, registers each PMU instance, configures event delivery, and saves PCI state for later recovery.
- Error handling uses AER callbacks: `cxl_error_detected()` is declared elsewhere, `cxl_slot_reset()` restores state and reattaches the memdev, and `cxl_reset_done()` warns if a secondary-bus reset wiped active endpoint decoder state.
- CPER event records are drained through `cxl_cper_work_fn()` and traced back into the owning memdev.

## Dependencies

- PCI, AER, DOE/CDAT, IRQ, workqueue, and MMIO helpers.
- Shared mailbox, topology, memdev, and PMU definitions from `cxlmem.h`, `cxlpci.h`, `cxl.h`, and `pmu.h`.
- CXL core helpers for command enumeration, firmware upload, feature discovery, sanitize notifications, and CPER integration.

## Integration Points

- Feeds `mem.c` by creating the `cxl_memdev` object that later binds on the CXL bus.
- Exposes RCD-only sysfs attributes such as `rcd_link_cap`, `rcd_link_ctrl`, and `rcd_link_status`.
- Registers PMUs consumed by the CXL PMU support and event records consumed by error-trace or health-management code.

## Risks

- Mailbox sequencing is hardware-sensitive; doorbell, payload length, and background-command handling must match the spec exactly.
- Sanitization is asynchronous and has both interrupt and polling modes, so state transitions around `poll_tmo_secs`, delayed work, and mailbox locking are easy to regress.
- PCI reset handling cannot fully restore lost HDM decoder state; the explicit instability warning in `cxl_reset_done()` is a sign that topology reset is dangerous when memory regions are active.

## Test/Build Signals

- Build signal: this file registers a `pci_driver` matched on the CXL Type-3 class code and must compile with all mailbox/event/PMU structures intact.
- Runtime signal: successful memdev creation, mailbox command execution, event IRQ setup, PMU registration, and sane behavior across PCI reset or CPER events are the main validation points.

