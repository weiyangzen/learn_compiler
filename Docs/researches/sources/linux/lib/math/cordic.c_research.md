# Research: sources/linux/lib/math/cordic.c

## Purpose
This file implements a fixed-point CORDIC rotation routine that converts an input angle into in-phase and quadrature coordinates. It provides a compact trigonometric helper for kernel users that cannot or should not use floating point.

## Important APIs/Data Structures
The exported API is `cordic_calc_iq(s32 theta)`, returning `struct cordic_iq` with `i` and `q` components. It uses the fixed-point macros and constants from `linux/cordic.h`, including `CORDIC_FIXED`, `CORDIC_FLOAT`, `CORDIC_ANGLE_GEN`, and `CORDIC_NUM_ITER`. The static `arctan_table` contains per-iteration fixed-point arctangent values.

## Control Flow
The routine initializes the vector to the CORDIC gain-compensated x-axis, normalizes the angle into a signed principal range, flips the x sign for angles outside plus or minus 90 degrees, and then iteratively rotates the vector toward the target angle. Each iteration shifts the current vector by the iteration count and adds or subtracts the table angle.

## Dependencies
It depends on `linux/module.h` for module metadata/export support and `linux/cordic.h` for types, constants, and fixed-point conversion. It assumes integer right shifts and fixed iteration count semantics are appropriate for the target architecture.

## Integration Points
The symbol is exported as `cordic_calc_iq` and is built when `CONFIG_CORDIC` selects `cordic.o`. Kernel drivers or libraries needing fixed-point sine/cosine-like coordinates can link against it.

## Risks
Accuracy is limited by the lookup table and fixed iteration count. Input normalization uses modulo arithmetic on fixed-point degrees, so overflow and boundary behavior around 180 and 360 degrees must remain consistent with the macros. Consumers must understand the scale of `struct cordic_iq` outputs.

## Test/Build Signals
The build is gated by `CONFIG_CORDIC` in the math Makefile. There is no listed direct KUnit test for this file, so validation is mainly compile coverage and any downstream users comparing expected fixed-point coordinates.
