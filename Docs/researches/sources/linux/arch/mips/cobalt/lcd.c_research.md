# Research: sources/linux/arch/mips/cobalt/lcd.c

## Purpose
- Registers the Cobalt LCD controller as a platform device with a fixed MMIO resource.

## Important APIs and Data Structures
- `cobalt_lcd_resource` maps `0x1f000000-0x1f00001f`.
- `cobalt_lcd_add()` allocates a `"cobalt-lcd"` platform device and attaches the resource.

## Control Flow
- On `device_initcall`, the code allocates the device, adds the resource, registers it, and frees the device object on failure.

## Dependencies
- Depends on platform-device APIs and an external driver matching `"cobalt-lcd"`.

## Integration Points
- Supplies board-specific LCD hardware to the generic driver model.

## Risks
- Resource registration is hardcoded; any board variant with a different LCD window would need code changes.

## Test/Build Signals
- Boot-time registration success is the main signal.
