# Research: sources/linux/drivers/net/ethernet/freescale/enetc/Kconfig

## Purpose
This Kconfig file defines the build-time feature switches for the NXP/Freescale ENETC Ethernet driver family, common NETC libraries, MDIO/PTP support, QoS support, and NETC block control.

## Important APIs/data structures
The important symbols are `FSL_ENETC_CORE`, `NXP_ENETC_PF_COMMON`, `NXP_NETC_LIB`, `NXP_NTMP`, `FSL_ENETC`, `NXP_ENETC4`, `FSL_ENETC_VF`, `FSL_ENETC_IERB`, `FSL_ENETC_MDIO`, `FSL_ENETC_PTP_CLOCK`, `FSL_ENETC_QOS`, and `NXP_NETC_BLK_CTRL`.

`FSL_ENETC` selects the common core, IERB, MDIO, PF common code, phylink, Lynx PCS, and DIMLIB. `NXP_ENETC4` selects the common core, MDIO, PF common code, NTMP support, phylink, and DIMLIB. `FSL_ENETC_VF` selects the core, MDIO, phylink, and DIMLIB. `FSL_ENETC_PTP_CLOCK` depends on QorIQ PTP support and a PF or VF driver. `FSL_ENETC_QOS` is a bool gated by ENETC and traffic-control scheduler support.

## Control flow
Kconfig has declarative dependency flow. Selecting a PF, v4 PF, or VF driver pulls in shared modules and supporting subsystems. `NXP_ENETC4` selects `NXP_NTMP`, which in turn allows `FSL_ENETC_CORE` to select `NXP_NETC_LIB` when NTMP is enabled. Optional PTP, QoS, MDIO, and block-control components are exposed as separate symbols.

## Dependencies
The file depends on kernel configuration symbols such as `PTP_1588_CLOCK_OPTIONAL`, `PCI_MSI`, `PCI`, `PHYLIB`, `PTP_1588_CLOCK_QORIQ`, `NET_SCH_TAPRIO`, and `NET_SCH_CBS`. It also selects networking components such as `PHYLINK`, `PCS_LYNX`, and `DIMLIB`.

## Integration points
The `Makefile` in the same directory consumes these symbols to choose objects. `enetc.c` is included in `fsl-enetc-core.o`, while `enetc4_debugfs.c` is included only under `NXP_ENETC4` and `DEBUG_FS`.

## Risks
Because several symbols are tristate while `NXP_NTMP` is bool, dependency propagation can be subtle for modular builds. Optional features such as PTP and QoS depend on other kernel subsystems and may compile out behavior expected by users. The v4 driver depends on `PCI_MSI` and `PTP_1588_CLOCK_OPTIONAL`, so platform configs missing those symbols will hide the driver.

## Test/build signals
Useful build signals are `allyesconfig`/`allmodconfig` coverage, building `FSL_ENETC`, `NXP_ENETC4`, and `FSL_ENETC_VF` as modules, and confirming the module names advertised in help text match the objects selected by `Makefile`.
