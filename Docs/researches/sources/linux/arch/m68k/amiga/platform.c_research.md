# Research: sources/linux/arch/m68k/amiga/platform.c

## Purpose
Registers platform devices and bus resources for detected Amiga onboard hardware and Zorro infrastructure.

## Important APIs/Data Structures
Defines `amiga_init_bus()`, `z_dev_present()`, and `amiga_init_devices()`. Uses static `struct resource` tables for Zorro windows, SCSI, IDE, and RTC ranges plus Gayle IDE platform data.

## Control Flow
If Zorro is present, `amiga_init_bus()` registers a platform device exposing Zorro II/III resource windows. `amiga_init_devices()` checks hardware-presence bits and registers platform devices for video, audio, floppy, storage controllers, keyboard, mouse, serial, parallel, and RTC chips. For IDE, it also attaches per-board Gayle platform data.

## Dependencies
Depends on hardware presence flags from `config.c`, Zorro autoconfig data, platform-device core, and Gayle IDE data structures.

## Integration Points
Runs via `subsys_initcall()` and `arch_initcall()`, bridging the legacy Amiga machine-detection layer to driver model consumers. Drivers later bind by the platform-device names created here.

## Risks
Device registration is heuristic and model-based. A mistaken hardware-present bit or Zorro product detection can instantiate the wrong device or resource range. Error handling returns early on some failures, so later devices may not register.

## Test/Build Signals
Built unconditionally for Amiga. Validation is correct platform-device population and successful driver binding for onboard Amiga peripherals.
