# Research: sources/linux/drivers/mmc/host/sdhci-pltfm.h

## Purpose
Shared header for SDHCI platform glue drivers. It defines platform configuration structures, host-private storage layout, optional big-endian byte-swap accessors, and helper prototypes exported by `sdhci-pltfm.c`.

## Important APIs/Data Structures
- `struct sdhci_pltfm_data` carries a controller-specific `sdhci_ops` pointer and initial `quirks`/`quirks2`.
- `struct sdhci_pltfm_host` stores the main clock, firmware clock-frequency override, transfer-mode shadow for special accessors, and aligned private storage.
- `sdhci_pltfm_priv()` returns the caller-private area following `struct sdhci_pltfm_host`.
- Big-endian byte-swap helpers `sdhci_be32bs_readl/readw/readb/writel/writew/writeb` are available under `CONFIG_MMC_SDHCI_BIG_ENDIAN_32BIT_BYTE_SWAPPER`.
- Public declarations include `sdhci_pltfm_init()`, `sdhci_pltfm_init_and_add_host()`, `sdhci_pltfm_remove()`, `sdhci_pltfm_clk_get_max_clock()`, and PM helpers.

## Control Flow
The header itself has no standalone runtime path. Its inline accessors do affect runtime when selected: transfer-mode writes are shadowed until a command write so the combined 32-bit transfer-mode/command register is updated in one big-endian access.

## Dependencies
- Includes Linux clock and platform-device APIs plus `sdhci.h`.
- Big-endian helpers depend on architecture I/O primitives such as `in_be32`, `out_be32`, `in_8`, and `clrsetbits_be32`.
- PM declarations mirror whether `CONFIG_PM_SLEEP` is enabled.

## Integration Points
- Platform SDHCI drivers include this header to allocate shared platform-private state and reach their own private data.
- `sdhci_pltfm_data` is the common contract for installing controller-specific ops and quirks during probe.
- The big-endian accessor set is used by controllers that expose little-endian SDHCI registers through a 32-bit byte-swapping bridge.

## Risks
- The private storage layout is shared by every platform driver; incorrect `priv_size` or casts can corrupt driver-private state.
- The transfer-mode shadow logic is subtle and only applies to the byte-swapped big-endian configuration.
- Stub PM functions return success when sleep PM is disabled, so callers must not rely on side effects in those builds.

## Test/Build Signals
- Header validation is compile-time: platform drivers must resolve structures, helpers, and conditional accessors.
- Big-endian configurations should specifically exercise command submission to verify the transfer-mode shadow path.
- PM-enabled and PM-disabled builds should both compile callers of `sdhci_pltfm_suspend()` and `sdhci_pltfm_resume()`.
