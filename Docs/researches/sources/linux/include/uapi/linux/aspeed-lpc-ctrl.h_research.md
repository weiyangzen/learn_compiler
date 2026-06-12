# Research: sources/linux/include/uapi/linux/aspeed-lpc-ctrl.h

## Purpose
`aspeed-lpc-ctrl.h` defines ioctls for controlling Aspeed LPC host windows, including flash and memory window mappings.

## Important APIs/Data Structures
Constants identify flash and memory windows. `struct aspeed_lpc_ctrl_mapping` carries window type, flags, address, offset, and size. Ioctls use magic `0xb2`: `ASPEED_LPC_CTRL_IOCTL_GET_SIZE` and `ASPEED_LPC_CTRL_IOCTL_MAP`.

## Control Flow
Userspace queries the available LPC window size, prepares a mapping for flash or memory, and asks the driver to map the requested host-visible LPC range.

## Dependencies
The header includes `linux/ioctl.h` and `linux/types.h`.

## Integration Points
It integrates BMC management software with Aspeed LPC control hardware and the kernel driver.

## Risks
Incorrect mappings can expose or alias host memory/flash regions. Address, offset, and size alignment must be validated by the driver and respected by userspace.

## Test/Build Signals
Signals include ioctl compile tests, get-size/map runtime tests, invalid window-type and bounds checks, and platform tests on Aspeed BMC hardware.
