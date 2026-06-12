# Research: sources/linux/drivers/net/mdio/mdio-ipq4019.c

## Purpose
Implements the Qualcomm IPQ4019/IPQ5018-family MDIO controller with clause 22 and clause 45 support and MDC clock-rate management.

## Important APIs/Data Structures
`struct ipq4019_mdio_data` stores MMIO base, optional Ethernet LDO-ready register, optional MDIO AHB clock, and selected MDC rate. Bus callbacks include C22/C45 read/write and `ipq_mdio_reset`.

## Control Flow
Probe maps registers, gets optional clock, selects or reads MDC rate, programs divider, maps optional LDO-ready resource, fills bus callbacks, and registers OF PHYs. Operations switch mode in `MDIO_MODE_REG`, program address/data registers, trigger commands, and poll busy clear. Reset optionally asserts Ethernet LDO readiness, sets/enables clock rate, delays, and restores the MDC divider.

## Dependencies
Depends on OF MDIO, platform MMIO, optional clocks, iopoll, delays, and PHYLIB.

## Integration Points
Matched by `qcom,ipq4019-mdio` and `qcom,ipq5018-mdio`. Child PHYs are discovered through OF, and clock-frequency controls the requested MDC rate.

## Risks
Divider selection only accepts powers of two from 8 to 256 and exact requested rates. Optional clock handling is delicate because reset calls `clk_set_rate`/enable. C45 operations require correct address phase ordering.

## Test/Build Signals
Build under `CONFIG_MDIO_IPQ4019`. Runtime signals include successful C22/C45 PHY scanning, valid divider programming near 2.5 MHz by default, LDO-ready setup on IPQ5018 resource layouts, and no busy timeouts.
