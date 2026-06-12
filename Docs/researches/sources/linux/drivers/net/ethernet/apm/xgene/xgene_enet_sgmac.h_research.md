# Research: sources/linux/drivers/net/ethernet/apm/xgene/xgene_enet_sgmac.h

## Purpose
- This header defines SGMII/SGMAC-specific PHY management macros, register addresses, status bits, speed enum, and extern ops tables.
- It is the variant-specific contract for `xgene_enet_sgmac.c`.

## Important APIs/Data Structures
- Macros encode PHY address, register address, PHY control, link speed extraction, internal PHY address, SGMII TBI/control/status/base-page registers, autoneg/link status bits, and SGMII enable value.
- `enum xgene_phy_speed` defines 10, 100, and 1000 speed codes used by SGMAC programming.
- Exports `xgene_sgmac_ops` and `xgene_sgport_ops`.

## Control Flow
- The header is declarative; SGMAC implementation uses it during reset, autonegotiation, link status polling, and speed programming.
- Main setup references the exported ops tables when the PHY mode is SGMII.

## Dependencies
- Requires bit macros and `struct xgene_mac_ops`/`struct xgene_port_ops` definitions from the include context.
- Used with `xgene_enet_main.h` and shared hardware definitions.

## Integration Points
- Connects SGMAC-specific constants to the common ops-based driver architecture.
- The exported ops are consumed by `xgene_enet_main.c` through `xgene_enet_setup_ops()`.

## Risks
- Incorrect status-bit or speed-code definitions can make link polling report false carrier state or program wrong speed.
- The internal PHY address is hard-coded, so hardware variants with different wiring would need changes.

## Test/Build Signals
- Build signal is successful compilation of SGMAC ops against this header.
- Runtime signal is accurate SGMII link and speed handling.
