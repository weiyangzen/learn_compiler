# Research: sources/linux/arch/powerpc/platforms/microwatt/rng.c

## Purpose
Initializes Microwatt use of the PowerISA DARN random instruction when available. It gives the platform an architectural hardware-RNG path without needing a separate device driver.

## Important APIs/Data Structures
Defines `microwatt_get_random_darn()` and `microwatt_rng_init()`, along with the sentinel `DARN_ERR`. The core integration point is the architecture random callback registration done during init.

## Control Flow
Initialization attempts up to ten DARN reads to prove the instruction returns a non-error value, and if successful registers the RNG capability for the platform. Each DARN read is wrapped in a helper that returns false when the CPU reports the architectural error token.

## Dependencies
Depends on `asm/archrandom.h`, CPU capability support, and a Microwatt CPU implementation that actually supports DARN. It is invoked from `microwatt_setup_arch()` in the platform setup file.

## Integration Points
Hooks platform bring-up into the generic PowerPC architectural random infrastructure. Once enabled, higher-level kernel randomness consumers can benefit without knowing anything about Microwatt specifically.

## Risks
The feature is opportunistic and silent on unsupported hardware, so diagnosing missing RNG acceleration requires understanding the DARN probe path. It also assumes repeated failures mean absence or unusability rather than a transient boot condition.

## Test/Build Signals
Build signal is successful compilation against archrandom helpers. Runtime signal is a successful DARN probe during boot and subsequent availability of hardware-backed randomness paths on Microwatt-capable CPUs.
