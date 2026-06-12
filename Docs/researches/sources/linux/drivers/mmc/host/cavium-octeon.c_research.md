# Research: sources/linux/drivers/mmc/host/cavium-octeon.c

## Purpose

`cavium-octeon.c` is the OCTEON platform glue for the shared Cavium MMC/eMMC driver. It allocates and configures `struct cvm_mmc_host`, maps OCTEON register resources, wires bus-locking, interrupt-enable, shared-power, and DMA erratum hooks, creates per-slot platform devices from child OF nodes, and delegates slot initialization to `cvm_mmc_of_slot_probe()`.

## Important APIs and Data Structures

- `struct cvm_mmc_host` from `cavium.h` is populated with OCTEON-specific register bases, offsets, DMA features, IRQ-lock settings, bus serializers, power GPIO, and optional DMA read fixup callbacks.
- `octeon_mmc_acquire_bus()` and `octeon_mmc_release_bus()` serialize either through the global `octeon_bootbus_sem` or a host-local semaphore for CIU3 systems.
- `octeon_mmc_int_enable()` writes interrupt status/enable registers with CIU3 differences.
- `octeon_mmc_set_shared_power()` reference-counts a global power GPIO across slots.
- `octeon_mmc_dmar_fixup()` and `_done()` implement the EMMC-17978 workaround by locking/unlocking an L2 cache region near the end of large DMA writes.

## Control Flow

Probe allocates the host, initializes locking, installs function pointers used by the shared core, enables model-specific DMA fixups, obtains the IO clock, and branches on compatible string. `cavium,octeon-7890-mmc` enables CIU3 behavior, large DMA addresses, SG DMA, IRQ handler locking, and up to nine IRQ resources. Older compatible devices use two IRQ resources, no SG, and negative DMA register offset handling.

The driver maps the primary EMM register resource and the separate DMA resource, sets a 64-bit DMA mask, clears bootloader-left pending interrupts, requests either the CIU3 command/DMA IRQs or the legacy combined IRQ, gets the optional shared `power` GPIO, stores host drvdata, creates child platform devices for each OF child, and calls the shared slot probe for each created slot.

Remove iterates all active slots through `cvm_mmc_of_slot_remove()`, disables DMA in `MIO_EMM_DMA_CFG`, and powers down the shared power GPIO reference.

## Dependencies

- The shared Cavium MMC core in `cavium.c`/`cavium.h`.
- OCTEON architecture APIs and symbols, including `octeon_get_io_clock_rate()`, `OCTEON_IS_MODEL()`, `octeon_bootbus_sem`, `CVMX_MIO_BOOT_CTL`, and cache-line constants.
- OF platform child-device creation/destruction, platform resources, GPIO consumer APIs, IRQ APIs, DMA mask setup, and MMC slot GPIO support.

## Integration Points

- Platform compatibles are `cavium,octeon-6130-mmc` and `cavium,octeon-7890-mmc`.
- Child nodes are transformed into platform devices and each child becomes an MMC slot through the common `cvm_mmc_of_slot_probe()` helper.
- The shared core calls the OCTEON bus/power/interrupt/fixup hooks through function pointers on `struct cvm_mmc_host`.
- On CN70XX, acquiring the bootbus also writes `CVMX_MIO_BOOT_CTL` to switch the MMC controller onto the bus.

## Risks

- Legacy and CIU3 interrupt models differ significantly; IRQ indexing and `need_irq_handler_lock` must stay aligned with hardware.
- The L2 cache locking workaround is model-specific, architecture-specific assembly, and only applies to large multi-block write DMA.
- Child platform devices created during probe must be destroyed on partial failure; remove currently removes slots but does not mirror all child destruction done on error.
- Shared power reference counting must remain balanced across slot probe errors, slot power changes, and remove.
- Negative `reg_off_dma` is intentional for shared register macros and could be broken by naive refactors.

## Test and Build Signals

- Build requires OCTEON MIPS architecture headers and the shared Cavium core.
- Probe should be tested on both legacy and `octeon-7890` compatible paths, including IRQ resource count differences.
- Runtime validation should include multiple slots, shared power GPIO transitions, bus serialization, SG DMA on CIU3, single-segment DMA on legacy devices, DMA error cleanup, and model-specific L2 fixup execution.
- Logs to watch include `devm_request_irq` errors, slot population failures, invalid power GPIO, and shared core command/DMA errors.
