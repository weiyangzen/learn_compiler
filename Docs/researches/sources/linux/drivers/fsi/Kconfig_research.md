# Research: sources/linux/drivers/fsi/Kconfig

## Purpose
This Kconfig file defines build-time configuration for the FSI subsystem, its master drivers, and selected FSI client drivers.

## Important APIs/Data Structures
The main `menuconfig FSI` enables the subsystem and selects `CRC4`. Options include `FSI_NEW_DEV_NODE`, master drivers for GPIO, hub, Aspeed ColdFire, AST2600 OPB, and I2CR, plus client drivers for SCOM, SBEFIFO, OCC, and I2CR SCOM.

## Control Flow
Configuration starts with `menuconfig FSI`; all subordinate options are guarded by `if FSI`. Each option declares dependencies such as `OF`, `GPIOLIB`, `GPIO_ASPEED`, `HAS_IOMEM`, `I2C`, `OF_ADDRESS`, or another FSI feature.

## Dependencies
The subsystem depends on Open Firmware device-tree support and CRC4. Specific drivers add dependencies on GPIO, Aspeed GPIO support, generic allocator, I2C, or SBEFIFO.

## Integration Points
Selections here control which objects in `drivers/fsi/Makefile` are built. The `FSI_NEW_DEV_NODE` option also changes userspace-visible char-device paths and numbering expectations.

## Risks
Changing `FSI_NEW_DEV_NODE` impacts userspace device names. Enabling a client without its required master or firmware/hardware path may build successfully but not probe useful devices.

## Test/Build Signals
Useful build signals are selected object files appearing through the Makefile and successful dependency resolution in Kconfig. Runtime signals depend on device-tree compatible nodes and matching hardware.
