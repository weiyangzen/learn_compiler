# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/si_enums.h

## Purpose
`si_enums.h` collects compact SI-specific bit definitions for priority marks, GFX/RLC status, and RLC save/restore offsets used by SI-era power and graphics code.

## Important APIs/data structures
- Defines priority flags such as `PRIORITY_MARK_MASK`, `PRIORITY_OFF`, and `PRIORITY_ALWAYS_ON`.
- Defines GFX status bits for power, clock, and light-sleep state.
- Defines RLC busy/status bitfields and packing macros `RLC_PUD`, `RLC_PDD`, `RLC_TTPD`, and `RLC_MSD`.
- Defines RLC descriptor offsets for save/restore and clear-state data.

## Control flow
There is no runtime control flow. The file provides preprocessor constants used by register programming logic in SI modules.

## Dependencies
The header is self-contained and guarded by `SI_ENUMS_H`. It is included by `si.c` and may be included by other SI GFX or power-management files.

## Integration points
These definitions support register field construction for RLC and GFX power/clock state management. They complement generated register headers by naming SI-era semantic values not supplied by generated offsets.

## Risks
Incorrect bit definitions can silently misprogram RLC timing or power state values. Because the header has no type checking, consumers must ensure masks and shifts match the hardware register layout.

## Test/build signals
Build signals are limited to successful preprocessing. Runtime confidence comes indirectly from successful GFX/RLC initialization, clock-gating operation, and absence of RLC timeout or graphics power-state failures.
