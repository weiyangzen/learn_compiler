# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gpio/base.c

## Purpose
`base.c` implements the common GPIO subdevice API: DCB lookup, logical get/set, reset, interrupt event routing, power-cable checks, and lifecycle handling.

## Important APIs/Data Structures
Public helpers include `nvkm_gpio_find`, `nvkm_gpio_set`, `nvkm_gpio_get`, and `nvkm_gpio_reset`. The file creates an `nvkm_event` with two event types over `func->lines`. `power_checks` lists DCB GPIO functions used to detect missing external power.

## Control Flow
Logical set/get first resolve a DCB GPIO entry, including an Apple iMac G4 quirk fallback, then dispatch to chip `drive` or `sense`. Interrupt init/fini delegates masking to chip code. The interrupt handler reads high/low status bits and notifies per-line events. Init optionally resets GPIOs on a DMI-matched MacBook and checks external power lines unless `NvPowerChecks=0`.

## Dependencies
It depends on DCB BIOS GPIO parsing, DMI matching, NVKM config options, the NVKM event framework, and chip function tables from `priv.h`.

## Integration Points
It is used by display, thermal, power, and RAM code that need board-specific GPIOs without knowing register layouts.

## Risks
BIOS GPIO log bits invert or encode direction/output semantics, so bad DCB data can drive the wrong level. Power checks can fail initialization on boards reporting asserted fault lines. Interrupt masks rely on correct chip line counts.

## Test/Build Signals
Runtime signals include correct GPIO reads/writes by tag/line, event notification on edge changes, and clear diagnostics for missing power cables.
