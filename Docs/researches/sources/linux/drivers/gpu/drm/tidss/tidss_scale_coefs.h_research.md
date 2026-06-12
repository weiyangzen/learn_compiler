# Research: sources/linux/drivers/gpu/drm/tidss/tidss_scale_coefs.h

## Purpose
Declares the TIDSS scaler coefficient structure and lookup function.

## Important APIs/Data Structures
`struct tidss_scale_coefs` contains `c2[16]`, `c1[16]`, and `c0[9]`, matching the phase/coefficient layout programmed by DISPC scaler register code. `tidss_get_scale_coefs` selects a table for a FIR increment and tap count.

## Control Flow
No runtime flow exists here. DISPC passes computed FIR increments and desired tap mode to the implementation.

## Dependencies
Includes Linux integer types and forward-declares `struct device` for logging context.

## Integration Points
Consumed by `tidss_dispc.c` scaling code.

## Risks
Array dimensions are part of the implicit register programming contract. Changing them requires coordinated DISPC register-write updates.

## Test/Build Signals
Compile verifies structure consumers. Runtime validation is scaler output quality and no missing-coefficient logs.
