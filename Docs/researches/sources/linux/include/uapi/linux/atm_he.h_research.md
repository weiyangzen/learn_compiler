# Research: sources/linux/include/uapi/linux/atm_he.h

## Purpose
`atm_he.h` defines a private ioctl for reading registers from FORE/HE ATM hardware.

## Important APIs/Data Structures
`HE_GET_REG` is an ATM SAR private ioctl using `atmif_sioc`. Register type constants identify PCI, RCM, TCM, and mailbox spaces. `struct he_ioctl_reg` carries register type, address, and value.

## Control Flow
Diagnostic userspace fills `he_ioctl_reg`, passes it via `atmif_sioc` to `HE_GET_REG`, and receives the register value from the driver.

## Dependencies
The header includes `linux/atmioc.h` and `linux/atmdev.h`.

## Integration Points
It integrates HE driver diagnostics with ATM ioctl infrastructure.

## Risks
Register access can expose hardware internals and may be invalid if the card revision differs. Address validation is driver-critical.

## Test/Build Signals
Signals include compile coverage, ioctl-number checks, valid register reads on supported hardware, and invalid register-type/address negative tests.
