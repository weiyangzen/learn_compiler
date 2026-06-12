# Research: sources/llvm-project/libc/src/__support/FPUtil/x86_64/fenv_x87_only.h

## Purpose
Implements the libc fenv API for x86 configurations where only x87 floating point environment state is available.

## Important APIs/Data Structures
The file defines `clear_except`, `test_except`, `get_except`, `set_except`, `raise_except`, `enable_except`, `disable_except`, `get_round`, `set_round`, `get_env`, and `set_env` in terms of the `x87` utilities and common translation helpers.

## Control Flow
Public functions translate FE_* macros to x87 bits, call the corresponding `x87` helper, and translate results back. Environment save/restore either copies a full `X87StateDescriptor` into `fenv_t` or maps through MXCSR-like 16-bit state for smaller `fenv_t` layouts. Default restore calls `initialize_x87_state`.

## Dependencies
It depends on stdint/fenv_t headers, bit helpers, x87 utility/common headers, attributes/config/optimization macros, architecture/compiler properties, and sanitizer helpers.

## Integration Points
`x86_64/FEnvImpl.h` includes this file for i386 targets without SSE. It provides the full fenv surface in that constrained environment.

## Risks
The `get_env` helper returns `void` while other fenv variants return `int`, so it depends on inclusion only in the x87-only branch and matching callers. Compact `fenv_t` mapping is heuristic. x87 environment load/store can affect pending exceptions and stack state if descriptors are malformed.

## Test/Build Signals
Tests should target 32-bit no-SSE builds, full and compact `fenv_t` sizes, default environment restore, exception masks/status, rounding modes, and denormal exception macro configurations.
