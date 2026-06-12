# Research: sources/linux/drivers/mtd/maps/physmap-gemini.c

## Purpose
`physmap-gemini.c` adds Cortina Gemini-specific setup to the generic physmap driver, validating flash type and wrapping map operations with pinctrl state changes.

## Important APIs/Data Structures
`struct gemini_flash` stores device and pinctrl state. `of_flash_probe_gemini()` is the exported helper called by `physmap-core.c`. Custom map operations wrap inline map read/write/copy operations with `gemini_flash_enable_pins()` and `gemini_flash_disable_pins()`.

## Control Flow
The helper returns immediately unless the device tree node is compatible with `cortina,gemini-flash`. It reads a syscon global status register, verifies the boot flash is parallel, warns if hardware width differs from DT bank width, gets `enabled` and `disabled` pinctrl states, sets the disabled state initially, then installs custom map operations.

## Dependencies
The file depends on OF, MFD syscon/regmap, pinctrl, MTD map helpers, and XIP-safe inline map operations.

## Integration Points
`physmap-core.c` calls this helper during OF map initialization. The helper mutates the map before chip probing so all probe and MTD accesses toggle the Gemini flash pins.

## Risks
It uses a single static `gf` pointer, so multiple Gemini flash devices would share state. Missing pinctrl states are logged but may leave pins permanently enabled or unmanaged. Hardware/DT width mismatch is only a warning.

## Test/Build Signals
Build is controlled by `CONFIG_MTD_PHYSMAP_GEMINI`. Runtime logs include no syscon, status-register read failure, non-parallel flash, missing pinctrl states, and successful Gemini initialization.
