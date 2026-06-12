# Research: sources/linux/drivers/net/ethernet/freescale/enetc/Makefile

## Purpose
This Makefile maps ENETC-related Kconfig symbols to kernel objects and per-module object lists. It defines how the shared ENETC core, PF/VF drivers, ENETC4 driver, MDIO, PTP, QoS, NTMP library, and NETC block control are built.

## Important APIs/data structures
The main build products are `fsl-enetc-core.o`, `nxp-enetc-pf-common.o`, `nxp-netc-lib.o`, `fsl-enetc.o`, `nxp-enetc4.o`, `fsl-enetc-vf.o`, `fsl-enetc-ierb.o`, `fsl-enetc-mdio.o`, `fsl-enetc-ptp.o`, and `nxp-netc-blk-ctrl.o`.

`fsl-enetc-core-y` includes `enetc.o`, `enetc_cbdr.o`, and `enetc_ethtool.o`. `nxp-enetc4-y` includes `enetc4_pf.o`, with `enetc4_debugfs.o` appended when `CONFIG_DEBUG_FS` is enabled. `fsl-enetc-$(CONFIG_PCI_IOV)` includes `enetc_msg.o`, and `fsl-enetc-$(CONFIG_FSL_ENETC_QOS)` includes `enetc_qos.o`.

## Control flow
Build control is purely declarative. Each `obj-$(CONFIG_...)` line decides whether a module or built-in object is emitted. The `*-y` and conditional `*-$(CONFIG_...)` lines then determine which translation units compose the object.

## Dependencies
The file depends on Kconfig symbols defined in the matching `Kconfig`. It assumes the listed C files exist in the ENETC directory and that shared objects expose symbols consumed by PF/VF/v4-specific drivers.

## Integration points
This file is the build integration point for `enetc.c`, `enetc.h`, `enetc4_debugfs.c`, and `enetc4_hw.h`. The shared core module houses the common netdev lifecycle and ring logic implemented in `enetc.c`; the v4 PF module conditionally gains debugfs support through `enetc4_debugfs.o`.

## Risks
Misplacing a source file in the wrong module can produce unresolved symbols or duplicated code paths. Conditional objects must match preprocessor guards; for example, `enetc4_debugfs.o` is built only when `CONFIG_DEBUG_FS` is enabled, while `enetc4_debugfs.h` provides no-op stubs otherwise.

## Test/build signals
The strongest signals are module builds for `CONFIG_FSL_ENETC_CORE`, `CONFIG_FSL_ENETC`, `CONFIG_NXP_ENETC4`, `CONFIG_FSL_ENETC_VF`, `CONFIG_FSL_ENETC_MDIO`, and `CONFIG_FSL_ENETC_PTP_CLOCK`, including configurations with and without `CONFIG_DEBUG_FS`, `CONFIG_PCI_IOV`, and `CONFIG_FSL_ENETC_QOS`.
