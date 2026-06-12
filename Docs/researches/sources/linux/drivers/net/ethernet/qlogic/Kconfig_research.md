# Research: sources/linux/drivers/net/ethernet/qlogic/Kconfig

## Purpose
- Defines the Kconfig menu for QLogic Ethernet drivers under the vendor selector `NET_VENDOR_QLOGIC`.
- Provides build-time switches for legacy QLogic, NetXen, qlcnic, QED core, QEDE Ethernet, and related optional features.

## Important APIs/Data Structures
- `NET_VENDOR_QLOGIC` is the top-level bool gated by `PCI`; disabling it hides all child QLogic driver prompts.
- Driver symbols include `QLA3XXX`, `QLCNIC`, `NETXEN_NIC`, `QED`, and `QEDE`.
- Feature symbols include `QLCNIC_SRIOV`, `QLCNIC_DCB`, `QLCNIC_HWMON`, `QED_SRIOV`, `QED_LL2`, `QED_RDMA`, `QED_ISCSI`, `QED_NVMETCP`, `QED_FCOE`, and `QED_OOO`.
- Selected dependencies include `FW_LOADER`, `ZLIB_INFLATE`, `CRC8`, `CRC32`, `NET_DEVLINK`, `PCI_IOV`, `DCB`, `HWMON`, and `PTP_1588_CLOCK_OPTIONAL`.

## Control Flow
- Kconfig first asks the vendor-level question; if enabled, it exposes individual driver and feature options.
- Tristate driver selections feed Kbuild object inclusion in the QLogic Makefile.
- Boolean feature symbols refine compiled capabilities for selected drivers but are not standalone modules.

## Dependencies
- Relies on PCI for all concrete drivers in this menu.
- Firmware-loading support is selected for qlcnic and NetXen.
- QEDE depends on QED and optional PTP clock support, while QED selects common library features needed by the core driver.

## Integration Points
- Drives `sources/linux/drivers/net/ethernet/qlogic/Makefile` through `CONFIG_*` symbols.
- Presents user-visible kernel configuration help for QLogic Ethernet hardware families.
- Feature symbols are consumed by child driver source and Makefiles outside this file.

## Risks
- Incorrect dependency declarations can expose invalid build combinations or hide supported hardware.
- Some bool features default to `y` when their parent dependency is present, so build coverage changes can be broad.
- Vendor-level disabling does not affect kernel behavior directly but prevents users from selecting all child drivers.

## Test/Build Signals
- Build signals are expected object inclusion for each enabled symbol, especially `CONFIG_NETXEN_NIC`, `CONFIG_QLCNIC`, `CONFIG_QED`, and `CONFIG_QEDE`.
- Kconfig validation should test allmodconfig, allyesconfig, and targeted configs with optional dependencies disabled.
- Runtime validation belongs to the selected child drivers; this file is validated by configuration and build traversal.
