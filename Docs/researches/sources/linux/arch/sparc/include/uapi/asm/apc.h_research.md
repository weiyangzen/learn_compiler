# Research: sources/linux/arch/sparc/include/uapi/asm/apc.h

## Purpose
Exposes the userspace ioctl and register/mask constants for the SPARC APC power-management device.

## Important APIs/Data Structures
- Ioctls `APCIOCGFANCTL`, `APCIOCSFANCTL`, `APCIOCGCPWR`, `APCIOCSCPWR`, `APCIOCGBPORT`, and `APCIOCSBPORT` define the `/dev/apc` control surface.
- Register offsets `APC_IDLE_REG`, `APC_FANCTL_REG`, `APC_CPOWER_REG`, and `APC_BPORT_REG` describe the APC register block.
- Value/mask constants such as `APC_FANCTL_HI/LO`, `APC_CPOWER_ON/OFF`, and `APC_BPORT_A/B` define valid bit-level semantics.

## Control Flow
Userspace issues ioctl commands carrying small integer payloads; the kernel APC driver interprets these constants and maps them to byte reads/writes of the APC register block.

## Dependencies
Depends on `<linux/ioctl.h>` for `_IOR`/`_IOW` encoding.

## Integration Points
Directly paired with `arch/sparc/kernel/apc.c`, which implements these ioctls and uses the register constants when programming hardware.

## Risks
Because this is UAPI, ioctl numbers and bit meanings are ABI-stable. The comment warning about board-dependent BPORT usage is the main operational risk: userspace can change platform-specific control lines with minimal safety checks.

## Test/Build Signals
Build signal is exported header compilation plus matching driver support in `apc.c`. Runtime validation comes from ioctl compatibility with `/dev/apc`.
