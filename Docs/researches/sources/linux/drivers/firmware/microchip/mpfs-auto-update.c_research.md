# Research: sources/linux/drivers/firmware/microchip/mpfs-auto-update.c

## Purpose
Implements firmware-upload support for PolarFire SoC FPGA Auto Update by writing upgrade images to SPI flash and asking the system controller to verify them.

## Important APIs/data structures
`mpfs_auto_update_priv` stores system-controller handle, MTD flash, firmware uploader, calculated bitstream slot size, and cancel flag. `fw_upload_ops` implements prepare, write, poll_complete, and cancel.

## Control flow
Probe obtains the system controller and flash, checks Auto Update availability with a security-service command, and registers a firmware uploader named `mpfs-auto-update`. Prepare calculates per-bitstream capacity. Write detects bitstream-info blobs versus bitstreams, updates the SPI directory if needed, erases/writes flash, honors cancel requests, and verifies upgrade images through a system-controller authenticate command.

## Dependencies
Uses firmware upload framework, MTD erase/read/write, Microchip MPFS system-controller transactions, cleanup attributes, math helpers, and platform driver infrastructure.

## Integration points
Userspace uploads images through the firmware upload interface. The driver coordinates with the PolarFire system controller and SPI flash layout expected by Auto Update firmware.

## Risks
Flash writes are destructive. Directory update is read-modify-erase-write and must preserve surrounding eraseblock content. Feature availability interpretation treats one response bit as disallowing Auto Update. Cancel is checked after flash write.

## Test/build signals
Built with `CONFIG_POLARFIRE_SOC_AUTO_UPDATE`. Runtime tests should cover unsupported firmware, capacity rejection, bitstream-info writes, directory updates, image verification pass/fail, and uploader unregister on remove.
