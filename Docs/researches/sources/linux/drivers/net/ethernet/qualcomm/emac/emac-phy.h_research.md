# Research: sources/linux/drivers/net/ethernet/qualcomm/emac/emac-phy.h

## Purpose
This header declares the EMAC PHY configuration entry point and forward-declares `struct emac_adapter` for users that need to initialize PHY/MDIO support without including the full PHY implementation.

## Important APIs and Data Structures
- Include guard `_EMAC_PHY_H_` prevents duplicate declarations.
- `struct emac_adapter;` forward-declares the adapter type used by the API.
- `int emac_phy_config(struct platform_device *pdev, struct emac_adapter *adpt);` is the single exported function from `emac-phy.c`.

## Control Flow
The header has no runtime control flow. It defines the compile-time contract: callers pass the platform device and adapter to `emac_phy_config()`, which returns `0` on successful MDIO/PHY setup or a negative errno on failure.

## Dependencies
The prototype depends on `struct platform_device` being visible to the including translation unit. The implementation behind this declaration depends on PHYLIB, MDIO, ACPI, OF, and EMAC adapter fields.

## Integration Points
The main EMAC driver includes this header to call PHY setup during probe. The returned configuration is later used by MAC bring-up code through `adpt->mii_bus` and `adpt->phydev`.

## Risks
Because the header only forward-declares `struct emac_adapter`, callers cannot inspect adapter fields through this header alone. Including code must already have appropriate platform-device declarations available.

## Test and Build Signals
Build success confirms that the main EMAC driver and `emac-phy.c` agree on the `emac_phy_config()` signature. Runtime success is visible through the implementation's MDIO bus registration and PHY discovery.
