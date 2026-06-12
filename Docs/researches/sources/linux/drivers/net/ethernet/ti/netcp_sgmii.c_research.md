# Research: sources/linux/drivers/net/ethernet/ti/netcp_sgmii.c

## Purpose
This file provides the small SGMII register-control helper layer used by TI NetCP Ethernet subsystem code. It resets SGMII ports, toggles runtime reset, reports link status, and programs SGMII operating modes for MAC-to-MAC, MAC-to-PHY, no-MDIO, forced, and fiber links.

## Important APIs/Data Structures
- `netcp_sgmii_reset(void __iomem *sgmii_ofs, int port)` asserts the per-port soft reset bit and busy-waits until hardware clears it.
- `netcp_sgmii_rtreset(void __iomem *sgmii_ofs, int port, bool set)` sets or clears the runtime reset bit and returns the previous state.
- `netcp_sgmii_get_port_link(void __iomem *sgmii_ofs, int port)` reads the per-port status register and returns link up/down as an integer.
- `netcp_sgmii_config(void __iomem *sgmii_ofs, int port, u32 interface)` selects advertisement/control register values from NetCP link-interface constants and waits for PLL lock plus link/autoneg completion.
- Register macros such as `SGMII_SRESET_REG`, `SGMII_CTL_REG`, `SGMII_STATUS_REG`, and `SGMII_MRADV_REG` compute per-port offsets; ports 0-1 and ports 2-3 use different base-offset formulas.

## Control Flow
- Reset flow writes `SGMII_SRESET_RESET`, then loops until the reset bit clears.
- Runtime reset flow reads the reset register, modifies `SGMII_SRESET_RTRESET`, writes it back, and issues `wmb()` so the state change is visible before callers continue.
- Configuration flow maps the requested interface mode to `mr_adv_ability` and `control`, clears the control register, polls status bit `SGMII_REG_STATUS_LOCK` up to 1000 sleep iterations, writes advertisement and control registers, then polls for link and optionally autonegotiation completion.
- Invalid interface values trigger `WARN_ONCE()` and return `-EINVAL`; PLL/link polling failures are logged but do not change the final success return in this implementation.

## Dependencies
- Includes `netcp.h` for NetCP link-interface constants and kernel helpers already pulled into that header.
- Uses MMIO helpers `readl()` and `writel()`, delay helper `usleep_range()`, bit helpers, barriers, and kernel diagnostics.
- Called by `netcp_ethss.c` for GBE/GBENU SGMII setup, link polling, and runtime reset handling.

## Integration Points
- `gbe_sgmii_config()` resets and configures SGMII ports through this file before opening a slave EMAC.
- `netcp_ethss_update_link_state()` combines this file's SGMII link bit with PHY link state to decide carrier and ALE port state.
- `gbe_sgmii_rtreset()` uses runtime reset during slave stop/start sequencing for non-XGMII NetCP variants.

## Risks
- `netcp_sgmii_reset()` busy-waits with no timeout; a stuck reset bit can hang the caller.
- `netcp_sgmii_config()` reports PLL lock failure but still returns `0`, so higher layers must rely on later link-state checks to catch unusable hardware.
- Port offset macros assume a fixed hardware layout; a wrong `port` value can address the wrong SGMII block.
- Interface constants must stay aligned with NetCP device-tree `link-interface` values and the switch statement here.

## Test/Build Signals
- Build coverage requires the NetCP Ethernet driver paths that compile this helper with `netcp.h`.
- Runtime signals include absence of `Invalid sgmii interface` warnings, absence of `serdes PLL not locked` errors, and carrier changes driven by `netcp_ethss_update_link_state()`.
- Useful hardware tests cover each configured link-interface mode, especially MAC-PHY with autonegotiation and forced/fiber modes where status masks differ.
