# Research: sources/linux/drivers/net/wwan/Kconfig

## Purpose
`drivers/net/wwan/Kconfig` defines configuration entries for the Linux WWAN subsystem and several WWAN drivers. It controls whether the WWAN core, debugfs support, simulated devices, MHI-based Qualcomm drivers, Qualcomm BAM-DMUX, RPMSG control, Intel IOSM, and MediaTek T7xx drivers are buildable.

## Important APIs and Data Structures
This is Kconfig metadata rather than C code. Important symbols are `WWAN`, `WWAN_DEBUGFS`, `WWAN_HWSIM`, `MHI_WWAN_CTRL`, `MHI_WWAN_MBIM`, `QCOM_BAM_DMUX`, `RPMSG_WWAN_CTRL`, `IOSM`, and `MTK_T7XX`. Dependency expressions include `GNSS || GNSS = n`, `DEBUG_FS`, `MHI_BUS`, `DMA_ENGINE && PM && QCOM_SMEM_STATE`, `RPMSG`, and `PCI`. `IOSM` selects `NET_DEVLINK` and conditionally `RELAY` when `WWAN_DEBUGFS` is enabled.

## Control Flow
The menu is gated by `menu "Wireless WAN"`. Most driver entries appear inside `if WWAN`, so they are only selectable when the WWAN core is enabled. User selections determine which Makefile objects are compiled.

## Dependencies
The Kconfig file depends on kernel configuration infrastructure and subsystem symbols from GNSS, debugfs, MHI, DMA, PM, RPMSG, PCI, devlink, and relay. The IOSM files in this work item are built only when `CONFIG_IOSM` is enabled.

## Integration Points
`drivers/net/wwan/Makefile` consumes the symbols defined here. The IOSM Makefile uses `CONFIG_WWAN_DEBUGFS` to optionally add debugfs/trace objects. `IOSM` selecting `NET_DEVLINK` is required by the listed devlink and coredump files.

## Risks
Incorrect dependencies can expose drivers in impossible build configurations. `WWAN_DEBUGFS` defaults to `y` when debugfs exists, which changes IOSM object composition and relay dependency. `IOSM` requires PCI and devlink; missing selects would cause link failures in the devlink implementation.

## Test/Build Signals
Build signals include `olddefconfig`/`allmodconfig` resolving symbols, `CONFIG_IOSM=m` building `iosm.o`, and `CONFIG_WWAN_DEBUGFS=n/y` correctly excluding or including `iosm_ipc_debugfs.o` and trace support.
