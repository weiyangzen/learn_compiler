# Research: sources/linux/drivers/crypto/starfive/jh7110-cryp.c

## Purpose
This file is the StarFive JH7110 crypto core driver. It owns platform probing, MMIO and clock/reset setup, DMA channel acquisition, shared device-list management, crypto engine lifecycle, and top-level registration/unregistration of the AES, hash, and RSA algorithm families that make up the `jh7110-crypto` module.

## Important APIs and Data Structures
- `struct starfive_dev_list`: global list and lock protecting available crypto devices.
- `starfive_cryp_find_dev()`: lookup helper that binds a transform context to the first available device instance.
- `starfive_dma_init()` / `starfive_dma_cleanup()`: request and release named `tx`/`rx` DMA channels.
- `starfive_cryp_probe()` / `starfive_cryp_remove()`: full platform lifecycle.
- Module parameter `side_chan`: enables an AES side-channel mitigation mode consumed by `jh7110-aes.c`.
- `struct starfive_cryp_dev`: shared device state is declared in `jh7110-cryp.h` and populated here.

## Control Flow
Probe allocates `starfive_cryp_dev`, maps the register resource, stores the physical base and DMA burst sizing, reads the `side_chan` module parameter into device state, gets/enables `hclk` and `ahb` clocks, deasserts reset, adds the device to the global list, requests DMA channels, allocates a one-queue-entry crypto engine, starts that engine, and then registers AES, hash, and RSA algorithm sets in order. On any failure it unwinds in reverse: unregisters earlier families when needed, exits the engine, releases DMA, removes the device from the list, disables clocks, and reasserts reset.

Removal performs the inverse steady-state teardown: unregister algorithms, exit the engine, release DMA, remove the device from the global list, disable clocks, and assert reset.

Transform initialization in other files calls `starfive_cryp_find_dev()`. That helper lazily assigns the first listed device to each context and reuses the cached pointer thereafter.

## Dependencies
- Platform driver, MMIO resource, clock, reset-control, DMA, and crypto engine kernel subsystems.
- Companion implementations `jh7110-aes.c`, `jh7110-hash.c`, and `jh7110-rsa.c` for family-specific algorithm registration.
- DT compatible `"starfive,jh7110-crypto"`.

## Integration Points
- Acts as the only platform driver entrypoint for the StarFive crypto block.
- Provides the shared `starfive_cryp_dev` used by AES/hash/RSA transform initialization.
- Exposes the `side_chan` module parameter that changes AES hardware initialization behavior in the AES file.
- The Makefile links this file with AES/hash/RSA pieces into a single `jh7110-crypto` module.

## Risks
- `starfive_cryp_find_dev()` just picks the first device in a global list. That is simple but provides no load balancing or topology awareness if multiple devices ever exist.
- Probe does not check return values from `clk_prepare_enable()` before continuing, so failures there would rely on downstream behavior rather than immediate unwind.
- Algorithm registration order matters; a partial-registration failure path must stay synchronized with the unregister sequence or leak registered algorithms.
- The engine queue depth is set to `1`, which simplifies serialization but can limit throughput.

## Test and Build Signals
- Build signals: `module_platform_driver(starfive_cryp_driver)` and `MODULE_DEVICE_TABLE(of, starfive_dt_ids)` show standard platform-driver integration.
- Runtime signals: probe errors are reported with `dev_err_probe()` for MMIO, clocks, reset, DMA, and engine creation/start failures.
- Configuration signal: the `side_chan` module parameter is documented in-module and directly changes runtime behavior.
