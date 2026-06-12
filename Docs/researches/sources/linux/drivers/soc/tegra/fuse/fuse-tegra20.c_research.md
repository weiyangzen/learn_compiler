# Research: sources/linux/drivers/soc/tegra/fuse/fuse-tegra20.c

## Purpose

This file provides the Tegra20-specific fuse implementation. Tegra20 needs direct MMIO reads during early boot but uses APB DMA for runtime fuse access, so this file supplies both paths and the SoC descriptor consumed by the common fuse driver.

## Important APIs/data structures

- `tegra20_fuse_read_early()`: reads a 32-bit fuse word from `FUSE_BEGIN + offset` using relaxed MMIO.
- `tegra20_fuse_read()`: runtime read path using APB DMA into a coherent 32-bit buffer while the fuse device is runtime-resumed.
- `tegra20_fuse_probe()`: requests the Tegra20 APBDMA channel, allocates coherent memory, initializes DMA slave config, completion, mutex, and assigns `fuse->read`.
- `dma_filter()`: restricts DMA channel selection to `"nvidia,tegra20-apbdma"`.
- `tegra20_fuse_add_randomness()`: mixes SKU, straps, chip ID, speedo/process IDs, and UID fuse words into kernel randomness.
- `tegra20_fuse_soc`: the exported `struct tegra_fuse_soc` for Tegra20.

## Control flow

Common early init calls `tegra20_fuse_init()`. That sets the early read callback, initializes revision from APBMISC/fuse data, runs `tegra20_init_speedo_data()`, and adds fuse-derived boot randomness. At platform probe time, the common driver calls `tegra20_fuse_probe()`, which claims APBDMA resources and installs the runtime read callback.

Each runtime read resumes the device, locks the APBDMA state, points the DMA source at the physical fuse offset, configures the channel, prepares a single device-to-memory transfer, waits up to 50 ms for completion, returns the copied word, then unlocks and runtime-suspends the device.

## Dependencies

The file depends on DMAengine, coherent DMA allocation, runtime PM, completions, mutexes, OF compatible matching for the APBDMA controller, and common Tegra fuse/APBMISC functions. Speedo classification is delegated to `tegra20_init_speedo_data()` from `speedo-tegra20.c`.

## Integration points

`tegra20_fuse_soc` is referenced by the common `tegra_fuse_match[]` table and legacy chip-ID fallback. Runtime NVMEM reads on Tegra20 go through the APBDMA path set here. Early UID and SKU data feed kernel randomness and global `tegra_sku_info`. The descriptor uses the shared `tegra_soc_attr_group` and reports fuse size `0x1f8` with spare bit base `0x100`.

## Risks

APBDMA channel discovery can defer probe indefinitely if the DMA controller is unavailable. Runtime reads return zero on DMA preparation failure or timeout, which can hide hardware/read failures from consumers. The `pm_runtime_resume_and_get()` error is returned as a `u32`, so negative errors become large unsigned values in the runtime read path. The DMA source address depends on `fuse->phys` being correctly set by common probe.

## Test/build signals

Build coverage requires `CONFIG_ARCH_TEGRA_2x_SOC`. Runtime validation includes successful `tegra20-apbdma` channel allocation, no `apb read dma timed out` warnings, working NVMEM reads from the `fuse` provider, and expected speedo/revision logs during boot. Probe deferral until APBDMA is registered is expected on some boot orders.
