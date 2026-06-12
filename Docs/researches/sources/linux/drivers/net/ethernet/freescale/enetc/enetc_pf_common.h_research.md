# Research: sources/linux/drivers/net/ethernet/freescale/enetc/enetc_pf_common.h

## Purpose
This header declares common PF helper APIs shared by ENETC PF implementations and provides a small inline helper for reading the ENETC IP revision.

## Important APIs and Data Structures
- Declares common MAC, netdev setup, MDIO, phylink, RSS key, and VLAN filter helpers implemented in `enetc_pf_common.c`.
- `enetc_get_ip_revision()` reads `ENETC_G_EIPBRR0` and masks `EIPBRR0_REVISION`.

## Control Flow
No standalone control flow exists. PF drivers include this header to call shared setup/cleanup helpers during probe, remove, and netdevice operations.

## Dependencies
- Includes `enetc_pf.h`, which brings in PF state and ENETC core definitions.
- The inline revision helper depends on global register mapping in `struct enetc_hw`.

## Integration Points
- Used directly by `enetc_pf.c` and `enetc4_pf.c`.
- The declared helpers connect PF drivers to common MDIO/phylink, ethtool, VLAN, and RSS setup logic.

## Risks
- The revision helper assumes `hw->global` is mapped; calling it before PF-only BAR validation would fault.
- API declarations expose common helpers but do not encode ordering requirements, such as initializing `pf->ops` before MAC setup.

## Test and Build Signals
- Build signal is successful compilation of both PF variants against the shared helper declarations.
- Runtime signal for the inline helper is correct selection of driver data and revision-specific behavior after probe.
