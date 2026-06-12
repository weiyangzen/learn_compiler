# Research: sources/linux/include/uapi/linux/parport.h

## Purpose
This header defines user-visible constants for the Linux parallel port subsystem, including port limits, magic configuration values, control/status bits, device classes, hardware mode flags, IEEE1284 mode flags, and transfer flags.

## Important APIs/Data Structures
`PARPORT_MAX` caps ports at 16. Magic constants describe absent, automatic, disabled, or probe-only IRQ/DMA/I/O settings. Control and status bit macros name strobe, autofeed, init, select, error, paper out, ACK, and busy lines. `parport_device_class` classifies IEEE1284 PnP devices. `PARPORT_MODE_*`, `IEEE1284_MODE_*`, `IEEE1284_DEVICEID`, `IEEE1284_EXT_LINK`, `IEEE1284_ADDR`, and `PARPORT_EPP_FAST*` define hardware capabilities and transfer modes.

## Control Flow
There are no functions or structs. Callers use these constants to interpret detected parallel port capabilities, negotiate IEEE1284 modes, classify attached devices, and configure block transfer behavior.

## Dependencies
The header has no include dependencies in its visible UAPI portion.

## Integration Points
It integrates with parport-aware drivers, legacy printer/scanner utilities, and IEEE1284 negotiation code. The constants are shared vocabulary between low-level port probing and userspace-visible configuration.

## Risks
Several magic values are negative and overlap by domain, so callers must interpret them in IRQ, DMA, disable, or I/O-high context. IEEE1284 mode bits mix mode values and flags, so code must not treat every value as mutually exclusive.

## Test/Build Signals
Build validation is include-only. Functional tests would query parallel port hardware capabilities and verify mode negotiation, PnP class decoding, and EPP/ECP transfer flag handling on supported hardware.
