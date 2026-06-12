# Research: sources/linux/arch/mips/cobalt/buttons.c

## Purpose
- Registers the Cobalt front-panel buttons as a simple platform device backed by a fixed MMIO resource window.

## Important APIs and Data Structures
- `cobalt_buttons_resource` describes the `0x1d000000-0x1d000003` memory region.
- `cobalt_add_buttons()` allocates a platform device named `"Cobalt buttons"` and attaches the resource.

## Control Flow
- During `device_initcall`, the file allocates the device, adds one resource, registers the device, and drops the reference on any failure path.

## Dependencies
- Depends on `platform_device` allocation/registration helpers and on a driver elsewhere matching the `"Cobalt buttons"` name.

## Integration Points
- Exposes board-specific button hardware to the generic platform-driver model.

## Risks
- The device name is literal and nonstandard; a mismatched driver name would leave the hardware unbound.

## Test/Build Signals
- Boot-time signal is successful platform-device registration without `-ENOMEM` or add-resource failures.
