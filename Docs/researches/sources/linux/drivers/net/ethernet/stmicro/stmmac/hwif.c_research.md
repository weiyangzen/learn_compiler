# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/hwif.c

## Purpose
This file selects and initializes the hardware callback interface for STMMAC variants. It reads hardware version IDs, chooses descriptor/DMA/MAC/PTP/TC/MMC/EST/VLAN operation tables, handles descriptor mode quirks, applies optional platform-specific setup, and publishes the assembled `mac_device_info` through `priv->hw`.

## Important APIs/Data Structures
- `struct stmmac_hwif_entry` maps a core type, minimum Synopsys ID, optional XGMAC device ID, register offsets, callback tables, setup hooks, and quirks.
- `stmmac_hw[]` contains entries for MAC100, GMAC, GMAC4 generations, XGMAC2, and XLGMAC.
- `stmmac_hwif_init()` is the main initializer.
- `stmmac_reset()` delegates reset to platform `fix_soc_reset` or DMA reset callback.

## Control Flow
- `stmmac_get_version()` reads the version register based on core type and records Synopsys/user IDs.
- Hardware selection scans `stmmac_hw[]` from newest to oldest, matching core type, minimum ID, and XGMAC device ID.
- Platform `mac_setup` can prefill callbacks and skip generic setup.
- Missing callbacks are filled from the selected entry, offsets are applied to `ptpaddr`, `mmcaddr`, and `estaddr`, and PTP clock ops are copied.
- DWMAC1 quirks select normal versus enhanced descriptors and ring versus chain mode.

## Dependencies
- Includes `common.h`, `stmmac.h`, FPE/PTP/EST/VLAN headers, `dwmac4_descs.h`, and `dwxgmac2.h`.
- Depends on callback symbols exported by the per-core implementation files.
- Uses devm allocation, register reads, and platform data from `struct plat_stmmacenet_data`.

## Integration Points
- Called early in driver probe before the main netdev paths use `stmmac_*` callback macros.
- Supplies FPE register tables, PTP/MMC/EST offsets, descriptor ops, DMA ops, MAC ops, TC ops, and VLAN ops.
- The selected quirks are saved in `priv->hwif_quirks` for later setup stages.

## Risks
- Table order matters because selection scans backward; adding older-compatible entries in the wrong position can shadow newer implementations.
- XGMAC entries require device ID matching, so version register decoding must be valid.
- Platform setup can partially override callbacks; code must preserve intended custom callbacks while filling only missing generic ones.
- Incorrect offsets break PTP, MMC, EST, or FPE access even if core traffic works.

## Test/Build Signals
- Build should link all callback symbols referenced by selected configurations.
- Runtime probe logs user/Synopsys IDs and selected core setup names.
- Bring-up validation includes reset, descriptor selection, ethtool stats, PTP, MMC, EST, VLAN, FPE, and queue mode behavior on each core family.
