# Research: sources/linux/drivers/mmc/host/cavium-thunderx.c

## Purpose

`cavium-thunderx.c` is the PCI glue driver for Cavium ThunderX eMMC hardware. It maps PCI BARs, enables the controller clock, configures ThunderX register offsets and DMA capabilities in `struct cvm_mmc_host`, registers MSI-X interrupts, creates per-slot OF platform devices, and delegates all MMC slot behavior to the shared Cavium core.

## Important APIs and Data Structures

- `struct cvm_mmc_host` is the central shared state; this file fills `base`, `dma_base`, `reg_off`, `reg_off_dma`, `clk`, `sys_freq`, bus semaphore, feature flags, and function hooks.
- `thunder_mmc_acquire_bus()` and `thunder_mmc_release_bus()` serialize shared hardware access with `host->mmc_serializer`.
- `thunder_mmc_int_enable()` clears pending interrupt bits and enables them through `MIO_EMM_INT_EN_SET`.
- `thunder_mmc_register_interrupts()` allocates one to nine MSI-X vectors and binds each vector to `cvm_mmc_interrupt()` with names from `cvm_mmc_irq_names[]`.
- PCI device matching uses vendor `PCI_VENDOR_ID_CAVIUM` and device ID `0xa010`.

## Control Flow

Probe allocates the host, enables the PCI device through managed PCI helpers, requests all regions, maps BAR0, points `dma_base` at the same BAR, sets ThunderX-specific register offsets, enables the controller clock, initializes locks, installs shared-core hooks, enables SG and big DMA address mode, sets a 48-bit DMA mask, clears stale command/DMA interrupt enables and DMA FIFO state, registers MSI-X interrupts, and scans OF children.

For each child node compatible with `mmc-slot`, probe creates a platform device under the PCI device and calls `cvm_mmc_of_slot_probe()` to create/register the `mmc_host`. On any error, it removes previously created slots, destroys child devices with get/put protection, disables the clock, and returns the failure. Remove unregisters slots, disables DMA, and disables the clock.

## Dependencies

- Shared Cavium MMC core and register definitions from `cavium.c`/`cavium.h`.
- PCI managed resource APIs, MSI-X vector allocation, OF child iteration, OF platform device creation, clock framework, DMA mask setup, semaphores, spinlocks, and IRQ APIs.
- Firmware must provide OF child slot nodes even though the parent is PCI-backed.

## Integration Points

- `cvm_mmc_of_slot_probe()` owns MMC host setup, OF MMC parsing, low-level slot init, and `mmc_add_host()`.
- Interrupts from all allocated MSI-X vectors converge on the shared `cvm_mmc_interrupt()` handler.
- The shared core calls ThunderX bus serialization and interrupt-enable hooks through the host function pointers.
- ThunderX uses the same MMIO BAR for core and DMA registers but with different offsets.

## Risks

- MSI-X allocation may return fewer than nine vectors; names and hardware events rely on the vector order matching `cvm_mmc_irq_names[]`.
- Error cleanup must manage OF-created platform devices correctly; the file uses `get_device()`/`put_device()` around destruction in the error path.
- The driver assumes OF children are present for slots under a PCI device; missing or malformed child nodes result in no hosts.
- Clock disable in the common error path can run after failures that occur before `clk_prepare_enable()` if future edits add earlier gotos.

## Test and Build Signals

- Build requires PCI, OF platform, clock, DMA, and the shared Cavium MMC core.
- Probe runtime should log `probed` after slot creation succeeds.
- Tests should cover MSI-X vector allocation, malformed slot nodes, multiple slots, SG DMA, command/data interrupts, remove after partial slot creation, and clock/DMA-mask failures.
- Static checks should verify BAR offset use, child-device lifetime, and that every active slot is passed to `cvm_mmc_of_slot_remove()`.
