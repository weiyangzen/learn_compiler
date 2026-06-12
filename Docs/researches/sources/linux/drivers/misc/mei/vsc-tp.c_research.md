# Research: sources/linux/drivers/misc/mei/vsc-tp.c

## Purpose
`vsc-tp.c` implements the SPI/GPIO transport layer for Intel Visual Sensing Controller devices. It provides ROM-mode transfers for firmware loading, runtime packet transfers for MEI VSC, interrupt/event notification, reset handling, and creation of the `intel_vsc` platform child.

## Important APIs/data structures
The private `struct vsc_tp` stores the SPI device, child platform device, GPIOs, sequence number, TX/RX packet buffers, wait queue, interrupt assertion counter, callback state, and locks. Runtime packet layouts are `struct vsc_tp_packet_hdr` and `struct vsc_tp_packet`. Exported namespace APIs include `vsc_tp_xfer()`, `vsc_tp_rom_xfer()`, `vsc_tp_reset()`, `vsc_tp_need_read()`, `vsc_tp_register_event_cb()`, and interrupt enable/disable/synchronize helpers.

## Control flow
Probe allocates transport state and packet buffers, maps ACPI GPIO resources, requests wake/reset GPIOs, initializes IRQ/work/locks, requests a falling-edge threaded IRQ, finds the single ACPI child, and registers a platform device named `intel_vsc` carrying the transport pointer as platform data. Runtime `vsc_tp_xfer()` builds a sync/cmd/len/seq packet, appends CRC, wakes firmware through GPIO handshake, exchanges SPI data, parses response fragments until header/payload/CRC are complete, validates CRC and sequence, and releases wake. ROM transfers use big-endian word conversion and wait for ROM readiness before one SPI exchange.

## Dependencies
The file depends on SPI, ACPI, GPIO descriptors, interrupts, workqueues, CRC32, polling helpers, and `vsc-tp.h`. It exports symbols under the `VSC_TP` namespace for the VSC firmware loader and MEI platform driver.

## Integration points
The transport instantiates `platform-vsc.c` by registering an `intel_vsc` child with the ACPI child fwnode. The event callback registered by the MEI VSC driver is invoked from work scheduled by the IRQ handler. Firmware initialization uses ROM transfers from `vsc-fw-loader.c`.

## Risks
GPIO polarity and ACPI mapping are critical. Packet parsing is stateful across repeated SPI exchanges and can return `-EAGAIN` on busy/ack/nack or incomplete data. CRC/sequence validation protects transport ordering, but failures reset higher layers. The header comment in `vsc-tp.h` says callbacks are interrupt context, while this implementation calls them from workqueue context; consumers should follow actual locking behavior.

## Test/build signals
Build requires SPI and ACPI/GPIO support. Runtime signals include matching ACPI IDs, successful GPIO acquisition, IRQ request, platform child registration, firmware ROM transfer success, runtime read/write transfers with valid CRC/sequence, and clean remove/shutdown.
