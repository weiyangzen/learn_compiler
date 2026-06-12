# Research: sources/linux/drivers/gpu/drm/xe/regs/xe_soc_remapper_regs.h

## Purpose
This small header defines SoC remapper register addresses used to configure or inspect graphics-to-SoC address remapping.

## Important APIs/Data Structures
The file exposes `SOC_REMAPPER_CONFIG0`, currently defined as `XE_REG(0x110)`.

## Control Flow
There is no function-level control flow. Callers use the register constant directly when programming remapper configuration.

## Dependencies
It includes `regs/xe_reg_defs.h`.

## Integration Points
It integrates with low-level SoC remapper setup code and any platform initialization path that requires remapper configuration.

## Risks
Because the header currently contains a single bare register, platform gating and semantic interpretation must live in callers. Expanding this file should preserve typed-register conventions.

## Test/Build Signals
Build coverage comes from remapper users. Runtime signals are correct SoC remap behavior during device initialization or memory/bridge access.
