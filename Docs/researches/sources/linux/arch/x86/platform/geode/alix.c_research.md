# Research: sources/linux/arch/x86/platform/geode/alix.c

## Purpose
This file detects PC Engines ALIX boards on Geode systems and registers GPIO-backed reset-button and LED devices for them.

## Important APIs/Data Structures
- `register_alix()` wires board-specific GPIO numbers into `geode_create_restart_key()` and `geode_create_leds()`.
- `alix_present()` scans BIOS memory for TinyBIOS or coreboot signatures.
- `alix_present_dmi()` provides a DMI-based fallback for recognized vendor/product pairs.
- `force` is a module parameter retained for compatibility to bypass hardware detection.

## Control Flow
- `alix_init()` runs at `device_initcall` time and exits immediately on non-Geode CPUs.
- It checks BIOS signatures in two regions/formats, then checks DMI, and on any match calls `register_alix()`.
- `register_alix()` creates one restart-key input device and three LED nodes using shared Geode helpers.

## Dependencies
- Requires `is_geode()` from `<asm/geode.h>`.
- Depends on DMI helpers, direct BIOS memory inspection, and the shared `geode-common` helper API.

## Integration Points
- Registers platform devices that are ultimately serviced by generic `gpio-keys-polled` and `leds-gpio` drivers.
- Uses hard-coded GPIO mappings for ALIX boards.

## Risks
- BIOS signature probing is firmware-format dependent and can fail on unrecognized revisions.
- The `force` parameter can create devices on the wrong machine if used incorrectly.
- Detection and GPIO mappings are board-specific and not self-validating after registration.

## Test/Build Signals
- Built when `CONFIG_ALIX` is enabled.
- Kernel log messages report forced detection or recognized ALIX board names.
- Success is visible through registered reset-key and LED devices at runtime.
