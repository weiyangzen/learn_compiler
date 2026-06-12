# Research: sources/linux/drivers/net/ethernet/ti/netcp_xgbepcsr.c

## Purpose
This file initializes and monitors the XGBE PCS-R/SerDes block used by TI NetCP 10G Ethernet. It applies fixed PHY-B SerDes configuration tables, enables the two XGMII lanes, waits for PLL lock, and performs a short lane lock/recovery check.

## Important APIs/Data Structures
- `struct serdes_cfg` describes masked register writes with `ofs`, `val`, and `mask`.
- Configuration arrays such as `cfg_phyb_1p25g_156p25mhz_cmu0`, `cfg_phyb_10p3125g_156p25mhz_cmu1`, `cfg_phyb_10p3125g_16bit_lane`, `cfg_phyb_10p3125g_comlane`, and `cfg_cm_c1_c2` encode the SerDes programming sequence.
- `netcp_xgbe_serdes_init(void __iomem *serdes_regs, void __iomem *xgbe_regs)` is the exported entry point used by the XGBE Ethernet subsystem setup.
- `reg_rmw()` is the central masked MMIO update macro.
- Helpers such as `netcp_xgbe_wait_pll_locked()`, `netcp_xgbe_check_link_status()`, and `netcp_xgbe_serdes_reset_cdr()` implement readiness and recovery checks.

## Control Flow
- `netcp_xgbe_serdes_init()` reads COMLANE state, toggles `POR_EN` if the SerDes appears already active, then calls `netcp_xgbe_serdes_config()`.
- SerDes configuration disables PLL, writes CMU tables, writes per-lane tables for two lanes, disables autonegotiation and link training, configures common lane settings, applies board-specific coefficients, enables PLL and lanes, waits up to 500 ms for both SGMII status lock bits, enables XGMII ports, and checks lane block lock.
- Lane status checking reads SerDes loss bits and PCS-R block-lock/error counters. It locks signal detect when a lane is stable, resets CDR when block lock is missing or errors saturate, clears block-error counts, and returns link status after a small retry loop.
- TBUS helpers select internal diagnostic addresses and read values used to decide whether CDR is centered.

## Dependencies
- Includes `netcp.h` for kernel/MMIO facilities and NetCP declarations.
- Uses `readl()`, `writel()`, `jiffies`, `msecs_to_jiffies()`, `time_after()`, `usleep_range()`, `mdelay()`, `cpu_relax()`, and kernel logging.
- Invoked from `netcp_ethss.c` in the `xgbe` device-tree path after XGBE subsystem and SerDes resources are mapped.

## Integration Points
- `set_xgbe_ethss10_priv()` maps the SerDes and XGBE registers; `gbe_probe()` then calls `netcp_xgbe_serdes_init()` before creating the NetCP XGBE instance.
- The XGBE switch/EMAC open path in `netcp_ethss.c` assumes this initialization has enabled the two XGMII ports and configured the lanes.
- PLL lock status comes from XGBE switch registers while SerDes programming uses the separate SerDes register range, so both resource mappings must match the hardware description.

## Risks
- The register tables are hard-coded for specific PHY-B rates, reference clock, lane width, and board comments; using them on mismatched hardware can silently produce no link.
- `netcp_xgbe_serdes_setup_cm_c1_c2()` accepts `cm`, `c1`, and `c2` parameters but does not use them; callers may assume tunability that is not implemented.
- `netcp_xgbe_serdes_check_lane()` can return `-ETIMEDOUT`, but `netcp_xgbe_serdes_config()` ignores that return and preserves the PLL-lock result.
- `PHY_A(serdes)` is defined as `0`, so PHY-A TBUS branches are dead in this build and PHY-B assumptions dominate.
- CDR/link recovery is timing-sensitive and uses short retry limits, which can make marginal hardware look like an intermittent bring-up failure.

## Test/Build Signals
- Build coverage comes from compiling NetCP XGBE support that references `netcp_xgbe_serdes_init()`.
- Runtime bring-up should avoid `XGBE serdes not locked: time out` and should log `XGBE: PCSR link is up` under debug when both lanes lock.
- Hardware validation should exercise cold boot and reinitialization paths, because active COMLANE state triggers the POR reset sequence.
