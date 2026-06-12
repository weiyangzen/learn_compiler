# Research: sources/linux/drivers/gnss/Kconfig

## Purpose
- Defines configuration entries for the GNSS receiver subsystem and its serial/USB receiver drivers.
- Presents the GNSS core as the common character-device layer and optional transport/vendor modules.

## Important APIs/Data Structures
- `GNSS` enables the core module.
- `GNSS_SERIAL` is a hidden helper selected by serial vendor drivers.
- `GNSS_MTK_SERIAL`, `GNSS_SIRF_SERIAL`, `GNSS_UBX_SERIAL`, and `GNSS_USB` select concrete receiver support.

## Control Flow
- Enabling `GNSS` opens the driver submenu.
- Serial vendor drivers depend on `SERIAL_DEV_BUS`; USB support depends on `USB`.
- Kconfig selection controls which objects the Makefile builds.

## Dependencies
- Depends on the serial device bus for UART-attached modules and USB core for USB-attached modules.
- Serial MTK and UBX select `GNSS_SERIAL`; SiRF implements its own serdev flow and does not select that helper here.

## Integration Points
- Connects board/device-tree-visible receiver drivers to the common GNSS userspace ABI.
- Module names in help text correspond to Makefile outputs such as `gnss-mtk`, `gnss-sirf`, `gnss-ubx`, and `gnss-usb`.

## Risks
- If a vendor serial driver forgets to select `GNSS_SERIAL` while using its helpers, builds can fail.
- Hidden helper symbols make dependency review important when adding new serial drivers.

## Test/Build Signals
- `menuconfig` should show vendor options only when their bus dependencies are met.
- Build matrices should cover core-only, each serial provider, and USB provider configurations.
