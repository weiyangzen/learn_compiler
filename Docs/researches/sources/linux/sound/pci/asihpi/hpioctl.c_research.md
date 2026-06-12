# Research: sources/linux/sound/pci/asihpi/hpioctl.c

## Purpose

`hpioctl.c` provides the Linux ioctl, PCI probe/remove, interrupt, and module lifecycle glue for AudioScience HPI adapters. It bridges user-space HPI message buffers, kernel HPI API calls, PCI resource setup, firmware-advertised adapter creation, stream data staging, and IRQ/polled adapter operation.

## Important APIs and Data Structures

Public functions include `hpi_send_recv()`, `asihpi_hpi_release()`, `asihpi_hpi_ioctl()`, `asihpi_adapter_probe()`, `asihpi_adapter_remove()`, `asihpi_init()`, and `asihpi_exit()`. Static state includes `adapters[HPI_MAX_ADAPTERS]`, `prealloc_stream_buf`, and `asihpi_irq_count`. IRQ handlers are `asihpi_isr()` and `asihpi_isr_thread()`. The code uses `struct hpi_ioctl_linux`, HPI message/response buffers, `struct hpi_adapter`, and `struct hpi_pci`.

## Control Flow

Ioctl handling validates `HPI_IOCTL_LINUX`, copies user message/response headers, clamps sizes, rejects create/delete adapter operations from applications, locates the adapter with `array_index_nospec()`, stages stream read/write buffers through a per-adapter `vmalloc()` buffer, calls `hpi_send_recv_ex()`, then copies the response and any read data back to user space. Probe enables PCI, maps BAR memory, sends `HPI_SUBSYS_CREATE_ADAPTER`, opens the adapter, checks mode and IRQ support, stores adapter state, and optionally requests a threaded IRQ. Remove disables IRQ generation, deletes the adapter, unmaps memory, frees IRQ/buffer state, and clears the adapter slot.

## Dependencies

The file depends on HPI core/common/message/debug headers, `hpimsgx.h`, Linux PCI, IRQ, uaccess, vmalloc, module parameter, nospec, and firmware declaration APIs.

## Integration Points

It is called by the ASI PCI driver front end and file operations. It exports `hpi_send_recv()` for in-kernel HPI users such as ALSA controls and `radio-asihpi`. It initializes and tears down `hpimsgx.c` through subsystem driver-load/unload messages.

## Risks

User pointer handling and response-size clamping are security-sensitive. Stream transfers reuse a mutable per-adapter buffer protected by a mutex; missing the mutex would corrupt concurrent users. Probe error unwinding must unmap only mapped BARs and free staged buffers. IRQ mode depends on adapter low-latency mode and handler availability.

## Test and Build Signals

Build signals include firmware names, exported symbol resolution, and ioctl prototype compatibility. Runtime signals include successful probe/remove, valid user ioctl round trips, rejected application create/delete messages, clean stream read/write copies, IRQ callback delivery in low-latency mode, and no leaks or stale adapter slots after probe failure.
