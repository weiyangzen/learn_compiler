# Research: sources/linux/drivers/net/can/usb/Kconfig

## Purpose
`drivers/net/can/usb/Kconfig` defines the configuration menu for USB-based SocketCAN interface drivers. It lets kernel builders select support for specific USB CAN adapters and records build-time dependencies such as USB, CAN RX offload, CRC16, devlink, and device-specific MFD support.

## Important APIs/data structures
This is Kconfig metadata, not C code. Symbols include `CAN_8DEV_USB`, `CAN_EMS_USB`, `CAN_ESD_USB`, `CAN_ETAS_ES58X`, `CAN_F81604`, `CAN_GS_USB`, `CAN_KVASER_USB`, `CAN_MCBA_USB`, `CAN_NCT6694`, `CAN_PEAK_USB`, and `CAN_UCAN`. The menu itself depends on `USB`.

## Control flow
Kconfig evaluation exposes a "CAN USB interfaces" menu only when USB is enabled. Each `tristate` symbol can be disabled, built in, or built as a module. `select` statements automatically pull helper subsystems for drivers that need them.

## Dependencies
All entries depend on the surrounding USB menu dependency. Individual dependencies include `CRC16` and `NET_DEVLINK` for ETAS ES58X, `CAN_RX_OFFLOAD` for GS USB and NCT6694, `NET_DEVLINK` for Kvaser USB, and `MFD_NCT6694` for Nuvoton NCT6694.

## Integration points
The selected symbols feed `drivers/net/can/usb/Makefile`, which maps each configuration symbol to object files or subdirectories. Help text documents user-visible module names and supported adapter families.

## Risks
Incorrect `select` or `depends on` metadata can produce build failures or missing runtime functionality. Help text and module-name statements must stay aligned with Makefile targets and actual driver files.

## Test/build signals
Signals include `menuconfig` showing expected USB CAN options, `make oldconfig` preserving symbols, and builds producing the modules named in help text, such as `gs_usb`, `kvaser_usb`, `etas_es58x`, and `nct6694_canfd`.
