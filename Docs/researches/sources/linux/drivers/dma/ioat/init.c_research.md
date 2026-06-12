# Research: sources/linux/drivers/dma/ioat/init.c

## Purpose
`init.c` is the IOAT lifecycle and probe layer. It detects supported PCI devices, enumerates channels, configures DMAengine capabilities, installs interrupts, runs hardware self-tests, registers sysfs/DCA hooks, and manages shutdown and PCIe error recovery.

## Important APIs/Data Structures
- Probe and lifecycle entry points: `ioat_pci_probe()`, `ioat_remove()`, `ioat_shutdown()`, `ioat_resume()`, `ioat_init_module()`, and `ioat_exit_module()`.
- Capability/setup helpers: `ioat3_dma_probe()`, `ioat_probe()`, `ioat_enumerate_channels()`, `ioat_alloc_chan_resources()`, and `ioat_free_chan_resources()`.
- Interrupt setup path: `ioat_dma_setup_interrupts()` plus `ioat_intr_quirk()` for masking writeback-related error interrupts on capable devices.
- Self-tests: `ioat_dma_self_test()`, `ioat_xor_val_self_test()`, and `ioat3_dma_self_test()`.
- Device allocation/release helpers: `alloc_ioatdma()` and `release_ioatdma()`.

## Control Flow
- Module init allocates the descriptor wrapper caches, then registers the PCI driver.
- PCI probe enables the device, maps BAR0, checks IOAT version, establishes a 64-bit DMA mask, allocates `struct ioatdma_device`, and hands control to `ioat3_dma_probe()`.
- `ioat3_dma_probe()` reads hardware capability bits, disables unsupported RAID features for specific chipsets, wires DMAengine method pointers, allocates SED pools if RAID16 is present, calls `ioat_probe()`, registers the DMAengine device, adds sysfs kobjects, optionally enables DCA, and applies PCIe relaxed-ordering and descriptor-prefetch settings.
- `ioat_probe()` creates the completion writeback pool, enumerates channels, sets up interrupts, and runs self-tests before exposing the device.
- Channel allocation writes the completion writeback address, allocates the maximum-size ring, enables LTR tuning for v3.4+, starts a null descriptor, and verifies the channel reaches active/idle state.
- Shutdown and AER paths mark channels down, delete timers, reset hardware, disable interrupts, and later clear `CHAN_DOWN` during resume.

## Dependencies
- Depends on `dma.c` for runtime submission/reset/interrupt handlers, `prep.c` for descriptor preparation callbacks, and `sysfs.c` for per-channel `quickdata` kobjects.
- Uses PCI, DMAengine, DMA mapping, DCA, timers/tasklets, DMA pools, and PCIe AER core services.
- Device/version detection depends on constants from `hw.h` and `registers.h`.

## Integration Points
- Publishes DMAengine operations such as memcpy, interrupt, XOR, XOR validation, PQ, and PQ validation depending on hardware capability bits.
- Registers the DMAengine device with `dma_async_device_register()` and exposes per-channel sysfs entries via `ioat_kobject_add()`.
- Optionally registers a DCA provider and exposes channel IRQ behavior configured in `dma.c`.

## Risks
- Probe logic is dense and highly feature-gated; capability masking mistakes can expose unsupported RAID/DCA combinations.
- Resource teardown mixes managed PCI resources with explicit DMA pool/cache cleanup and per-channel frees, so error unwinding must stay aligned.
- Self-tests are a hard gate for activation; false negatives from timing or interrupt issues disable the driver entirely.
- Some behavior is hardware-generation-specific, including the SKX version override, Broadwell interrupt quirk, and v3.4 LTR handling.

## Test/Build Signals
- Strongest runtime signal is the built-in self-test sequence: memcpy plus XOR validation must succeed before probe completes.
- Build signals include successful PCI driver registration, DMAengine method wiring, and cache/pool creation.
- The file also exposes practical smoke-test points: probe success, interrupt setup success, and DMA channel allocation reaching active or idle state.
