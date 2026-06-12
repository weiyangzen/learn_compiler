# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h

## Purpose

`vega10_inc.h` is an aggregation header for Vega10 ASIC register definition headers used by the powerplay hardware-manager implementation. It does not define runtime logic; it centralizes register defaults, offsets, and shift/mask definitions for the thermal, MP, graphics, and NBIO register blocks.

In this work item, `vega10_baco.c` and `vega10_hwmgr.c` include this header so they can refer to SOC15 register names and bit masks such as `mmTHM_BACO_CNTL`, `mmBACO_CNTL`, and related field masks.

## Important APIs/Data Structures

This file does not declare functions or structures. Its important exported surface is the set of included generated/register headers:

- `asic_reg/thm/thm_9_0_default.h`
- `asic_reg/thm/thm_9_0_offset.h`
- `asic_reg/thm/thm_9_0_sh_mask.h`
- `asic_reg/mp/mp_9_0_offset.h`
- `asic_reg/mp/mp_9_0_sh_mask.h`
- `asic_reg/gc/gc_9_0_default.h`
- `asic_reg/gc/gc_9_0_offset.h`
- `asic_reg/gc/gc_9_0_sh_mask.h`
- `asic_reg/nbio/nbio_6_1_default.h`
- `asic_reg/nbio/nbio_6_1_offset.h`
- `asic_reg/nbio/nbio_6_1_sh_mask.h`

## Control Flow

There is no runtime control flow. Compile-time flow is the include guard followed by the register-header includes. Source files include this once to obtain register symbols used in register reads, writes, and SOC15 BACO command tables.

## Dependencies

- Depends on generated or maintained ASIC register headers under `asic_reg/`.
- Consumers usually also depend on SOC15 access macros and block identifiers from other headers, because this header only supplies register names and masks.

## Integration Points

- `vega10_baco.c` uses these definitions in BACO command tables for NBIF and THM registers.
- `vega10_hwmgr.c` includes it alongside `soc15_common.h`, SMU headers, and hardware-manager headers to access Vega10 register-level fields while configuring DPM, sensors, and hardware state.
- The header lets multiple Vega10 powerplay source files use one consistent register definition set.

## Risks

- Register definition drift is high impact: wrong offsets or masks would cause incorrect hardware programming in BACO, thermal, clock, or DPM paths.
- Since this is a broad include aggregator, consumers may compile because a symbol is transitively present here rather than through a narrower dependency, making future include cleanup sensitive.
- It gives no semantic context for registers; source files must still program them in hardware-required order.

## Test/Build Signals

- Build signal: compile errors in consumers identify missing or renamed register symbols.
- Static validation signal: references such as `THM_BACO_CNTL__...` and `BACO_CNTL__...` resolve through this header's include chain.
- Runtime signal: correct hardware behavior from BACO transitions, sensor reads, and DPM setup indirectly validates that register offsets and masks match Vega10 hardware.
