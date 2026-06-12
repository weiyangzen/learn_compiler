# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/psp_v13_0.h

## Purpose
`psp_v13_0.h` declares the PSP v13 callback installer and the SPI ROM update timeout used by the v13 implementation.

## Important APIs/Data Structures
The header defines `PSP_SPIROM_UPDATE_TIMEOUT` as 60000 milliseconds and declares `psp_v13_0_set_psp_funcs`.

## Control Flow
There is no executable logic. The timeout constant influences polling behavior in the implementation.

## Dependencies
It depends on `amdgpu_psp.h` for `struct psp_context`.

## Integration Points
Common PSP version dispatch includes this header for the setter. SPI ROM update code in `psp_v13_0.c` uses the timeout definition.

## Risks
The timeout value is part of user-visible flashing behavior: too short causes false failures, too long can stall callers during hardware failure. The header is otherwise only a thin declaration layer.

## Test/Build Signals
Compile/link success for v13 PSP dispatch and runtime SPI ROM polling duration are the relevant signals.
