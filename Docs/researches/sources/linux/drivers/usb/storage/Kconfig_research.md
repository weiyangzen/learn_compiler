# Research: sources/linux/drivers/usb/storage/Kconfig

## Purpose
This file defines the Kconfig options for USB Mass Storage, USB Attached SCSI, and multiple device-specific USB storage subdrivers. It controls which modules are built and documents high-level user-visible support boundaries.

## Important APIs/Data Structures
The central symbol is `USB_STORAGE`, a tristate depending on `SCSI`. Feature symbols include `USB_STORAGE_DEBUG`, `USB_STORAGE_REALTEK`, `REALTEK_AUTOPM`, `USB_STORAGE_DATAFAB`, `USB_STORAGE_FREECOM`, `USB_STORAGE_ISD200`, `USB_STORAGE_USBAT`, `USB_STORAGE_SDDR09`, `USB_STORAGE_SDDR55`, `USB_STORAGE_JUMPSHOT`, `USB_STORAGE_ALAUDA`, `USB_STORAGE_ONETOUCH`, `USB_STORAGE_KARMA`, `USB_STORAGE_CYPRESS_ATACB`, `USB_STORAGE_ENE_UB6250`, and `USB_UAS`.

## Control Flow
Kconfig has declarative control flow. Most subdriver options are only visible inside `if USB_STORAGE`, so the base mass-storage driver must be selected before those choices are available. `USB_UAS` is outside that block but still depends on both `SCSI` and `USB_STORAGE`.

## Dependencies
`USB_STORAGE` depends on SCSI and notes that `BLK_DEV_SD` is normally needed for disk-like devices. `USB_STORAGE_ONETOUCH` depends on input support being built in or tied to `USB_STORAGE`. `REALTEK_AUTOPM` depends on Realtek card-reader support and power management.

## Integration Points
These symbols feed the storage Makefile, selecting the base `usb-storage` module, optional device-specific modules, debug object inclusion, and `uas`. The help text also establishes module names such as `usb-storage`, `ums-datafab`, `ums-freecom`, `ums-alauda`, `ums-cypress`, and `ums-eneub6250`.

## Risks
Incorrect dependency expression can expose non-buildable combinations. Users may enable `USB_STORAGE` without the SCSI disk driver and then see devices bind but not produce block disks. `USB_UAS` depends on `USB_STORAGE`, so disabling classic storage also disables UAS in this configuration.

## Test/Build Signals
Build validation should exercise `USB_STORAGE=y/m`, `USB_STORAGE_DEBUG`, each listed subdriver as module or built-in where supported, and `USB_UAS`. Kconfig validation should confirm prompts and module names match Makefile targets.
