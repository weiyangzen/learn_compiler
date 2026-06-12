# Research: sources/linux/arch/mips/cobalt/led.c

## Purpose
- Registers the Cobalt LED block with board-specific device naming so Qube and RaQ systems bind different LED drivers.

## Important APIs and Data Structures
- `cobalt_led_resource` maps `0x1c000000`.
- `cobalt_led_add()` chooses `"cobalt-qube-leds"` or `"cobalt-raq-leds"` based on `cobalt_board_id`, then registers a platform device.

## Control Flow
- During `device_initcall`, the file branches on board ID, allocates the chosen platform device, adds the MMIO resource, and registers it.

## Dependencies
- Depends on `cobalt_board_id` definitions from `cobalt.h` and a matching LED driver for each device name.

## Integration Points
- Connects early board identification from setup code to LED driver selection.

## Risks
- Unknown or new board IDs fall into the RaQ path, which may bind the wrong LED driver.

## Test/Build Signals
- Visible signal is successful LED platform registration and correct driver match for Qube versus RaQ boards.
