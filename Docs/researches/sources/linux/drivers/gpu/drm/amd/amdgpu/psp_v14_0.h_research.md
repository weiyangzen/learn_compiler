# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/psp_v14_0.h

## Purpose
`psp_v14_0.h` declares the PSP v14 callback installer and the SPI ROM update timeout.

## Important APIs/Data Structures
It defines `PSP_SPIROM_UPDATE_TIMEOUT` as 60000 milliseconds and declares `psp_v14_0_set_psp_funcs`.

## Control Flow
The header has no executable flow. The timeout controls polling in the v14 SPI ROM update implementation.

## Dependencies
It includes `amdgpu_psp.h` for `struct psp_context`.

## Integration Points
It connects PSP version dispatch to `psp_v14_0.c` and provides the timeout constant used by SPI update waits.

## Risks
Changing the timeout affects VBIOS flash behavior. The header itself does not expose the implementation's broad callback surface.

## Test/Build Signals
Compilation of v14 PSP code and runtime SPI update polling are the relevant signals.
