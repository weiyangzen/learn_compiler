# Research: sources/linux/arch/powerpc/include/asm/heathrow.h

## Purpose
Catalogs register offsets and control bits for the Heathrow Mac I/O controller. It is a platform register-definition header for classic Apple PowerPC systems.

## Important APIs/Data Structures
- Offsets such as `HEATHROW_MBCR`, `HEATHROW_FCR`, and `HEATHROW_AUX_CNTL_REG` locate control registers.
- `HRW_*` bit definitions describe media-bay, IDE, SCC, sound, SWIM, and clock/reset control.
- `HRW_DEFAULTS` encodes the default feature set enabled on some desktop G3 systems.

## Control Flow
- There is no executable logic in this header.
- Platform code reads or writes Heathrow control registers using these offsets and bit masks to power, reset, or route attached devices.

## Dependencies
- Depends on kernel-only inclusion and on the surrounding PowerMac I/O infrastructure for actual MMIO access.

## Integration Points
- Used by PMac platform, media-bay, IDE, serial, audio, and floppy-related code that touches Heathrow feature control.

## Risks
- Several bits are documented as uncertain or inverse-logic, which makes maintenance error-prone.
- Chip-control mistakes can power down buses or leave devices in reset.

## Test/Build Signals
- Build coverage is light because this is a pure definition header.
- Runtime validation depends on correct peripheral bring-up and media-bay behavior on Heathrow-based machines.
