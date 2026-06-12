# Research: sources/linux/include/uapi/linux/atm_eni.h

## Purpose
`atm_eni.h` defines ENI ATM adapter private ioctl payloads for memory dumping and multiplier tuning.

## Important APIs/Data Structures
`struct eni_multipliers` carries TX, RX, and reserved bandwidth multipliers. `ENI_MEMDUMP` requests adapter memory dump behavior through `atmif_sioc`, and `ENI_SETMULT` applies multiplier settings.

## Control Flow
Userspace opens or references an ATM interface, wraps ENI-specific data in `atmif_sioc`, and issues the private SAR ioctl to inspect memory or set multipliers.

## Dependencies
The header includes `linux/atmapi.h`, `linux/atmioc.h`, and `linux/atmdev.h`.

## Integration Points
It integrates diagnostic/configuration tools with the ENI ATM driver through the ATM private ioctl range.

## Risks
Private driver ioctls are hardware-specific and may not exist on other ATM devices. Multiplier changes can affect traffic scheduling and throughput.

## Test/Build Signals
Signals include UAPI compilation, ioctl-number compatibility, ENI hardware tests for `ENI_MEMDUMP` and `ENI_SETMULT`, and rejection on non-ENI devices.
