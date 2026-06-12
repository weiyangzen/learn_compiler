# Research: sources/linux/drivers/memstick/host/jmb38x_ms.c

## Purpose
`jmb38x_ms.c` implements a PCI MemoryStick host driver for JMicron JMB38x/JMB385/JMB390 readers. It registers one memstick host per detected slot, translates memstick requests into controller TPC commands, handles IRQ-driven completion, supports FIFO/register/DMA transfers, and manages power/interface mode programming.

## Important APIs and Data Structures
- Module parameter `no_dma` disables DMA use.
- `struct jmb38x_ms_host` holds per-slot MMIO address, lock, tasklet, timer, active request, command flags, FIFO packing state, interface mode, and backpointers.
- `struct jmb38x_ms` holds the PCI device and a flexible array of memstick host pointers.
- MMIO register and bit definitions cover DMA, TPC, host control, status, interrupts, pads, clock control, and PCI power-control registers.
- Main request APIs are `jmb38x_ms_submit_req()`, `jmb38x_ms_req_tasklet()`, `jmb38x_ms_issue_cmd()`, `jmb38x_ms_isr()`, and `jmb38x_ms_complete_cmd()`.
- Host configuration is handled by `jmb38x_ms_set_param()` and reset/power helpers.

## Control Flow
PCI probe enables the device, requests BAR regions, programs PMOS/clock control, counts slot BARs, allocates a chip container, allocates each memstick host, requests a shared IRQ per host, and adds hosts to the memstick core.

When the memstick core submits work, `jmb38x_ms_submit_req()` schedules a tasklet. The tasklet pulls requests with `memstick_next_req()` and calls `jmb38x_ms_issue_cmd()`. Command issue validates media presence, initializes command flags and FIFO state, chooses register access for short transfers, DMA for long transfers unless disabled, or FIFO interrupts for PIO. It starts a timeout timer, turns on the LED, and writes the TPC command register.

The shared IRQ handler acknowledges interrupt status, maps controller errors to request errors, services FIFO readiness by transferring data, records TPC completion and short read data, detects media changes, and completes the command once both command and data paths are ready. Completion disables transfer resources, unmaps DMA when used, turns off the LED, and immediately chains to the next memstick request unless removal/timeout forces termination.

## Dependencies
- PCI core for device probing, config-space writes, BAR mapping, DMA mask setup, and shared interrupts.
- Memstick core for `memstick_alloc_host()`, `memstick_add_host()`, `memstick_next_req()`, `memstick_detect_change()`, and host callbacks.
- DMA mapping APIs and highmem mapping for long-data scatterlist transfers.
- Tasklets and timers for request dispatch and timeout aborts.

## Integration Points
- Kconfig symbol `MEMSTICK_JMICRON_38X` builds this file as `jmb38x_ms.o`.
- PCI device table matches JMicron MemoryStick device IDs.
- Host capabilities advertise `MEMSTICK_CAP_PAR4 | MEMSTICK_CAP_PAR8`.
- `msh->request` and `msh->set_param` are assigned to the driver entry points used by upper memstick card drivers.
- Suspend/resume loops over all slots, suspends/resumes memstick hosts, re-enables PMOS, and triggers detect change after resume.

## Risks
- Shared IRQ and tasklet paths rely on `host->lock`; completion can chain new requests inside the interrupt context.
- DMA is attempted for long data but short or non-long data is forced to register/FIFO paths; alignment and length handling in `io_pos` must remain exact.
- Timeout abort uses the same completion path as normal IRQ completion and can race with late hardware interrupts.
- Slot counting assumes memory BARs of length 256; unusual PCI resource layouts can hide slots.
- Removal must disable request submission before killing tasklets and completing pending requests to avoid use-after-free.

## Test and Build Signals
- Build target is `jmb38x_ms.o` under `CONFIG_MEMSTICK_JMICRON_38X`.
- Runtime signals include successful PCI probe, one or more `memstick_add_host()` calls, media insert/remove IRQs, successful DMA and PIO transfers, and timeout recovery.
- Test coverage should include `no_dma=1`, serial/4-bit/8-bit interface changes, suspend/resume, removal during active transfer, and multi-slot devices.
