# Research: sources/linux/drivers/gpib/agilent_82350b/agilent_82350b.c

## Purpose
- Implements the GPIB driver for HP/Agilent/Keysight 82350A, 82350B, and 82351A PCI/PCIe adapters.
- Wraps a TMS9914-compatible controller with board-specific PCI resource mapping, interrupt handling, SRAM FIFO acceleration, and `struct gpib_interface` registration.

## Important APIs/Data Structures
- Uses `struct agilent_82350b_priv` from the local header for PCI device, MMIO windows, IRQ, model, event bits, and TMS9914 state.
- Accelerated I/O is handled by `agilent_82350b_accel_read()` and `agilent_82350b_accel_write()` using SRAM, transfer counters, and event bits.
- Standard GPIB operations delegate to TMS9914 helpers for commands, addressing, polling, EOS, line status, and controller state.
- Exposes two GPIB interfaces: `agilent_82350b_unaccel_interface` and accelerated `agilent_82350b_interface`.

## Control Flow
- Module init registers a PCI id table driver and then registers both GPIB interfaces with the common GPIB layer.
- Attach code finds a matching PCI device, maps model-specific BARs, requests IRQs, tests SRAM, configures interrupt/event registers, sets T1 timing, resets the TMS9914, and brings the board online.
- Interrupt handling reads board event status, records FIFO completion bits, forwards TMS9914 status to `tms9914_interrupt_have_status()`, and wakes waiters.
- Accelerated reads/writes split transfers into FIFO-sized blocks, wait for buffer-end or terminal-count events, and fall back to TMS9914 byte paths for edge cases such as EOS or final EOI bytes.
- Detach disables interrupts, resets the board, unmaps regions, releases PCI resources, drops the PCI device reference, and frees private data.

## Dependencies
- Depends on PCI APIs, MMIO accessors, GPIB common core, TMS9914 helper driver, PLX9050 definitions for 82350A, wait queues, and IRQ handling.
- Uses local register definitions from `agilent_82350b.h`.

## Integration Points
- Registers Linux-GPIB interfaces consumed by userspace through the common GPIB core.
- PCI device table supports PLX-subdevice 82350A plus Agilent 82350B/82351A IDs.
- TMS9914 helper functions implement much of the IEEE-488 protocol behavior.

## Risks
- FIFO acceleration is sensitive to holdoff state, event-bit clearing, transfer-counter math, and the decision to send the EOI byte outside the FIFO.
- BAR layout differs across 82350A/B/82351A models; wrong model detection maps the wrong resources.
- Interrupt event bits are shared between ISR and waiters under spinlock; missed clears can hang transfers.
- The PCI probe stub only returns success, so actual board association relies on the GPIB attach path rather than probe-time initialization.

## Test/Build Signals
- Build success checks PCI, TMS9914, and GPIB core API compatibility.
- Runtime signals include successful `gpib_register_driver()`, attach logs for BARs/IRQ, SRAM self-test success, interrupt-driven read/write completion, and clean detach/unregister.
- Regression coverage should compare accelerated and unaccelerated read/write paths, EOS handling, EOI writes, timeouts, device clear, and shared IRQ behavior.
