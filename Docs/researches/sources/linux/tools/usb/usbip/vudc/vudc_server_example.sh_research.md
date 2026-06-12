# Research: sources/linux/tools/usb/usbip/vudc/vudc_server_example.sh

## Purpose

`vudc_server_example.sh` demonstrates creating a ConfigFS USB gadget, binding it to `usbip-vudc`, and exporting it with `usbipd --device`.

## Important APIs/Data Structures

The script variables `CONFIGFS_MOUNT_POINT`, `GADGET_NAME`, `ID_VENDOR`, `ID_PRODUCT`, and `FUNC_DIR` control the example gadget.

## Control Flow

It enters ConfigFS, creates a gadget and ACM function, links it into one configuration, sets vendor/product IDs, loads `usbip-vudc` if needed, binds the gadget to `usbip-vudc.0`, and starts the daemon in device mode.

## Dependencies

It depends on bash, ConfigFS USB gadget support, the `usbip-vudc` kernel module, root privileges, and installed `usbipd`.

## Integration Points

It is a practical setup companion for `device_driver` and `usbipd --device` export paths.

## Risks

The script uses `set -e` and creates fixed names without cleanup. Re-running can fail if the gadget already exists or if ConfigFS is not mounted.

## Test/Build Signals

Success is a visible gadget under ConfigFS, `usbipd --device` running, and `usbip list -r <server>` showing `usbip-vudc.0`.
