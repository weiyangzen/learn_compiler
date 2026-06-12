# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/clk/priv.h

## Purpose
This private header defines the internal NVKM clock callback interface and shared constructors used by chip-specific clock implementations.

## Important APIs/Data Structures
It defines `nvkm_clk(p)` and `struct nvkm_clk_func`, whose callbacks cover init, fini, read, calc, prog, tidy, static pstate arrays, and clock domains. It declares `nvkm_clk_ctor`, `nvkm_clk_new_`, and legacy NV04 PLL callback helpers.

## Control Flow
No standalone flow exists. The callback table controls the generic `base.c` lifecycle and pstate programming sequence.

## Dependencies
It includes `<subdev/clk.h>` and assumes BIOS PLL and NVKM PLL value types for the legacy PLL declarations.

## Integration Points
Every clock implementation in this subset includes this header directly or indirectly. It is the central ABI between generic clock policy and hardware-specific clock programming.

## Risks
Callbacks are optional only where `base.c` checks for NULL; required callbacks such as `read` must be provided for active domains. Static pstate arrays imply ownership and destructor behavior in `base.c`.

## Test/Build Signals
Compile all clock files to catch callback signature drift. Runtime failures often appear as invalid clock source errors, NULL callback faults, or pstate parsing without matching domains.
