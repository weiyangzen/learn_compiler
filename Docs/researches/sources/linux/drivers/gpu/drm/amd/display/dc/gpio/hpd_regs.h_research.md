# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/hpd_regs.h

## Purpose
Provides shared HPD register descriptor macros and structures for hot-plug-detect GPIO pins.

## Important APIs/Data Structures
Defines `struct hpd_registers` with embedded GPIO descriptors plus interrupt status and toggle filter control registers. Defines `struct hpd_sh_mask` for HPD sense and connect/disconnect delay fields.

## Control Flow
No runtime flow. Macros expand HPD GPIO and interrupt/filter register initializer lists based on an HPD instance ID.

## Dependencies
Includes `gpio_regs.h` and expects including factory files to define `REG`, `REGI`, and `SF_HPD`.

## Integration Points
Per-generation factories use this header to build HPD descriptor arrays consumed by HPD hardware objects outside this file set and by GPIO service open paths.

## Risks
The `ONE_MORE_*` helpers encode field-number naming that differs from zero-based HPD array indices, so macro changes can easily shift HPD field selection.

## Test/Build Signals
Factory compilation validates macro expansion. Runtime HPD sense and filter programming validate descriptor correctness.
