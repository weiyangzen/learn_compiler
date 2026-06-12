# Research: sources/linux/drivers/media/platform/nvidia/tegra-vde/vde.c

## Purpose

This file is the platform-driver core for the NVIDIA Tegra Video Decoder Engine. It owns device probing, register mapping, IRQ completion, runtime/system PM, IRAM reservation, IOMMU setup/teardown, secure buffer allocation, SoC capability tables, and registration of the V4L2 mem2mem layer.

## Important APIs/Data Structures

- `tegra_vde_writel()`, `tegra_vde_readl()`, and `tegra_vde_set_bits()` wrap MMIO access and emit trace events.
- `tegra_vde_alloc_bo()` and `tegra_vde_free_bo()` allocate driver-owned DMA buffers, build SG tables, map them for DMA, and optionally map them into the VDE IOVA domain.
- `tegra_vde_isr()` completes `decode_completion` for the sync-token interrupt.
- `tegra_vde_probe()`, `tegra_vde_remove()`, and `tegra_vde_shutdown()` implement the platform lifecycle.
- `tegra20_vde_soc`, `tegra30_vde_soc`, `tegra114_vde_soc`, and `tegra124_vde_soc` describe H.264 support and decoded format lists.

## Control Flow

Probe allocates `struct tegra_vde`, maps named register resources (`sxe`, `bsev`, `mbe`, `ppe`, `mce`, `tfe`, `ppb`, `vdma`, `frameid`), gets clocks/resets/IRQ, initializes OPP data, reserves the IRAM pool, initializes locks and completion state, sets up IOMMU, enables runtime PM with autosuspend, power-cycles the block once, allocates `secure_bo`, and finally calls `tegra_vde_v4l2_init()`.

Runtime resume acquires resets and powers up through Tegra powergate or genpd plus clock enable. Runtime suspend power-gates when needed, disables the clock, and releases resets. Remove unregisters V4L2, frees the secure buffer, disables runtime PM, flushes DMABUF mappings, deinitializes IOMMU, and returns IRAM to the gen_pool.

## Dependencies

The file depends on Linux platform, clock, reset, interrupt, PM runtime, DMA mapping, gen_pool, and Tegra SoC powergate/OPP helpers. It integrates with the local `vde.h` declarations, H.264 decode functions, tracepoints, IOMMU helpers, DMABUF cache cleanup, and V4L2 setup in `v4l2.c`.

## Integration Points

Device-tree matching uses compatible strings for Tegra20/30/114/124 VDE variants. The V4L2 front end consumes the SoC coded-format tables and `struct tegra_vde` hardware resources. The H.264 backend relies on the shared MMIO helpers, IRAM address, secure buffer, and `decode_completion`.

## Risks

Power sequencing is SoC-sensitive: reset acquire/release, powergate behavior, and warm-reboot shutdown handling are intentionally explicit. The DMA buffer path has two address modes depending on IOMMU availability; changing one side can break `v4l2.c` buffer handling. System suspend locks `vde->lock` before force suspend and unlocks only on resume, so error paths must preserve lock balance.

## Test/Build Signals

Build signals are successful compilation of the `tegra-vde` platform driver and references to the H.264 decode functions. Runtime signals include all named MMIO resources resolving from DT, IRAM pool allocation, successful IOMMU initialization, sync-token IRQ request, `v4l2 device registered` from `v4l2.c`, and decode interrupts completing without timeout in the backend wait path.
