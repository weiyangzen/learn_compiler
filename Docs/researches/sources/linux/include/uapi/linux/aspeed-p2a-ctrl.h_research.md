# Research: sources/linux/include/uapi/linux/aspeed-p2a-ctrl.h

## Purpose
`aspeed-p2a-ctrl.h` defines userspace controls for Aspeed PCI-to-AHB bridge windows.

## Important APIs/Data Structures
Access flags include `ASPEED_P2A_CTRL_READ_ONLY` and `ASPEED_P2A_CTRL_READWRITE`. `struct aspeed_p2a_ctrl_mapping` carries address, length, and flags. Ioctls use magic `0xb3`: `ASPEED_P2A_CTRL_IOCTL_SET_WINDOW` and `ASPEED_P2A_CTRL_IOCTL_GET_MEMORY_CONFIG`.

## Control Flow
Userspace queries bridge memory configuration, then sets a PCI-to-AHB window with the desired address, length, and access mode. The driver programs the bridge accordingly.

## Dependencies
The header includes `linux/ioctl.h` and `linux/types.h`.

## Integration Points
It integrates BMC host-access tooling with the Aspeed P2A control driver.

## Risks
Read-write bridge mappings can expose sensitive host or BMC memory. Length and address validation are security-critical, and callers must handle hardware-specific alignment constraints.

## Test/Build Signals
Signals include UAPI compilation, ioctl-number stability, read-only/read-write mapping tests, memory-config query tests, and invalid range negative tests.
