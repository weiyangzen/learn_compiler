# Research: sources/linux/drivers/mmc/host/cavium.c

## Purpose

`cavium.c` is the shared MMC/eMMC core for Cavium OCTEON and ThunderX controllers. It implements MMC host operations, command/response type overrides, slot switching, power/clock/bus-width programming, PIO-like internal data-buffer transfers, external DMA setup and completion, common interrupt handling, device-tree slot parsing, and slot add/remove helpers used by both platform and PCI frontends.

## Important APIs and Data Structures

- `cvm_mmc_irq_names[]` names the shared interrupt causes used by frontend IRQ registration.
- `cvm_mmc_cr_types[]`, `struct cvm_mmc_cr_type`, and `struct cvm_mmc_cr_mods` translate Linux MMC command/response semantics into hardware command/response type XOR fields.
- `struct cvm_mmc_host` stores shared hardware state, current request, SG iterator, DMA flags, slot table, power and bus hooks, register offsets, and frontend-specific function pointers.
- `struct cvm_mmc_slot` stores one slot's `mmc_host`, bus ID, cached switch/RCA state, clock, and sample skew counts.
- `cvm_mmc_ops` supplies MMC `.request`, `.set_ios`, `.get_ro`, and `.get_cd`.
- Exported helpers are `cvm_mmc_interrupt()`, `cvm_mmc_of_slot_probe()`, and `cvm_mmc_of_slot_remove()`.

## Control Flow

Requests begin in `cvm_mmc_request()`, which acquires the shared bus through the frontend hook and switches to the target slot. Multi-block read/write commands use `cvm_mmc_dma_request()`, while other commands are encoded into `MIO_EMM_CMD`. For non-DMA commands with data, reads initialize an SG iterator and writes pre-copy data into the controller data buffer. Watchdog timeout and status-mask registers are programmed before command issue.

DMA requests validate required data/stop shape, switch slots, program watchdogs, set `current_req`, encode `MIO_EMM_DMA`, map the SG list, set up either single DMA or FIFO SG DMA, enable command/DMA error and completion interrupts, run optional frontend DMA fixup, and write the DMA command. Interrupt handling clears pending bits, checks switch errors, ignores in-progress DMA, drains internal data buffers for non-DMA data commands, detects host-done bits, converts response status into Linux errors, finishes DMA/unmaps SG, copies command responses, performs DMA cleanup on errors, completes the request, runs fixup-done hooks, and releases the shared bus.

`cvm_mmc_set_ios()` acquires the bus, switches to the slot, handles power-on/off/up through shared power GPIO or regulator, converts Linux bus width/timing into hardware fields, clamps clock to 52 MHz, programs switch values when changed, updates watchdogs, and releases the bus. Slot probe parses OF, applies MMC caps/limits, initializes hardware for the bus ID, and registers the host.

## Dependencies

- Register and bitfield definitions from `cavium.h`.
- Linux MMC core, MMC/SD card helpers, slot GPIO helpers, regulators, DMA mapping, scatterlist iteration, GPIO consumer APIs, OF parsing, interrupts, bitfield helpers, delays, and time constants.
- Frontend drivers must provide MMIO bases, register offsets, system frequency, interrupt-enable hook, bus acquire/release hooks, and optional shared-power/DMA-fixup hooks.

## Integration Points

- `cavium-octeon.c` and `cavium-thunderx.c` both call `cvm_mmc_of_slot_probe()` and register `cvm_mmc_interrupt()` for hardware IRQs.
- Slot OF properties include `reg`, common MMC binding properties, legacy `cavium,bus-max-width`, `spi-max-frequency`, and sample skew properties `cavium,cmd-clk-skew` and `cavium,dat-clk-skew`.
- Card-detect and write-protect integrate through generic MMC GPIO helpers.
- Power integrates through either common regulators or a frontend-provided global shared power GPIO.

## Risks

- All slots share hardware and the bus lock is intentionally held from request entry until completion interrupt; missing release paths would deadlock all slots.
- Command/response type XOR translation is hardware-specific and must remain synchronized with MMC core command flags.
- SG DMA is limited to 16 elements and 8-byte-aligned DMA addresses; single DMA has address-width differences controlled by frontend flags.
- DMA error cleanup writes a null-data DMA command and depends on response bus ID.
- Slot switching caches RCA and switch state; stale cache values could corrupt multi-slot operation.
- `cvm_mmc_dma_request()` treats malformed DMA requests as `-EINVAL` and calls `mrq->done()` directly after releasing bus; frontend and MMC-core assumptions should be checked before changing this path.

## Test and Build Signals

- Build requires both shared header definitions and at least one frontend to instantiate the core.
- Runtime signals include switch error logs, pending DMA FIFO count errors, bad pre-command status logs, DMA prepare failures, and `mmc_add_host()` errors.
- Tests should cover single-slot and multi-slot switching, regulator and global-power modes, clock/bus-width/timing transitions, non-DMA data buffer reads/writes, single SG DMA, multi-SG DMA, DMA errors, command timeouts/CRC errors, and card-detect/write-protect GPIOs.
- Static checks should inspect DMA map/unmap symmetry, bus acquire/release symmetry, `current_req` lifetime, and frontend hook nullability.
