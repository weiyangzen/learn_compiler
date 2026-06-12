# Research: sources/linux/drivers/net/phy/nxp-c45-tja11xx.h

## Purpose
`nxp-c45-tja11xx.h` is the local interface between the main NXP Clause 45 TJA11xx PHY driver and its optional MACsec implementation. It defines shared private driver state and provides MACsec function declarations or no-op stubs depending on `CONFIG_MACSEC`.

## Important APIs/data structures
The key structure is `struct nxp_c45_phy`, which stores per-device data, the `phy_device`, MII timestamper, PTP clock and capabilities, TX/RX timestamp queues, PTP mutex, timestamping mode flags, RGMII delay values, external timestamp state, optional MACsec state pointer, and miscellaneous flags. The header declares `VEND1_PORT_FUNC_ENABLES` and forward-declares `struct nxp_c45_macsec`. MACsec-facing APIs are `nxp_c45_macsec_config_init()`, `nxp_c45_macsec_probe()`, `nxp_c45_macsec_remove()`, and `nxp_c45_handle_macsec_interrupt()`.

## Control flow
There is no standalone runtime flow in this header. At compile time, `IS_ENABLED(CONFIG_MACSEC)` selects either real MACsec prototypes or inline stubs. The main driver can therefore call the MACsec hooks unconditionally, and the calls become no-ops returning success when MACsec is disabled.

## Dependencies
The header depends on `linux/ptp_clock_kernel.h` for PTP types and on surrounding driver includes for phylib, skb, mutex, and timestamping types where the structure is used. It is included by the main NXP C45 driver and the MACsec companion file.

## Integration points
`struct nxp_c45_phy` is the shared `phydev->priv` contract. PTP code in `nxp-c45-tja11xx.c` uses the timestamping fields, while `nxp-c45-tja11xx-macsec.c` uses `priv->macsec`. The stubs preserve the parent driver's buildability without MACsec.

## Risks
Because this header exposes shared private state, field changes can silently break both PTP and MACsec code. Stub behavior must stay semantically compatible with the real functions: config init must be safe to call before MACsec probe, remove must tolerate absent state, and interrupt handling must be harmless when disabled. The header lacks an include guard in the visible source, which can become a build risk if included multiple times in one translation unit.

## Test/build signals
Build signals are successful compilation of the NXP C45 driver with MACsec enabled and disabled. Runtime signals include valid `phydev->priv` initialization before PTP/MACsec hooks, no crashes on non-MACsec-capable devices, and clean removal paths when PTP queues and MACsec state coexist.
