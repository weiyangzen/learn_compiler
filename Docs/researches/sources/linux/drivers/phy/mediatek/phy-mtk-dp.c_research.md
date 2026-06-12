# Research: sources/linux/drivers/phy/mediatek/phy-mtk-dp.c

## Purpose
- Implements a MediaTek DisplayPort PHY control driver.
- Initializes default lane driving parameters, configures link rate and spread-spectrum clocking, and resets the PHY digital block.

## Important APIs/Data Structures
- `struct mtk_dp_phy` stores the shared `regmap`.
- `mtk_dp_phy_init()` bulk-writes default driving parameters to all four lanes.
- `mtk_dp_phy_configure()` consumes `opts->dp` for link-rate and SSC configuration.
- `mtk_dp_phy_reset()` toggles `DP_GLB_SW_RST_PHYD`.
- `mtk_dp_phy_dev_ops` exposes `.init`, `.configure`, and `.reset`.

## Control Flow
- Probe expects `dev->platform_data` to contain a `struct regmap **`, allocates private data, creates a generic PHY, stores driver data, and creates a non-DT lookup when needed.
- Init writes the same six-word driving parameter block to lane0 through lane3.
- Configure maps link rates 1620, 2700, 5400, and 8100 to RBR/HBR/HBR2/HBR3 register encodings, then sets or clears `TPLL_SSC_EN`.
- Reset deasserts, waits briefly, and reasserts the PHY digital reset bit.

## Dependencies
- Uses generic PHY DisplayPort configure options, regmap, platform driver infrastructure, and delays.
- The driver is not OF matched directly in this file; it relies on platform data from its parent integration.

## Integration Points
- DisplayPort controller code can pass the regmap pointer through platform data and call generic PHY ops.
- Non-DT lookup name `"dp"` is created for platform consumers.

## Risks
- Missing platform data fails probe with `-EINVAL`.
- Unsupported DP link rates return `-EINVAL`.
- Bulk writes assume contiguous lane driving registers with identical layout.

## Test/Build Signals
- Build is controlled by `CONFIG_PHY_MTK_DP`.
- Runtime validation is successful probe from a parent device, valid link-rate programming, and DP link training at requested rates.
