# Research: sources/gcc/libsanitizer/ubsan/ubsan_signals_standalone.h

## Purpose
Declares the standalone deadly-signal initialization hook for UBSan.

## Important APIs/Data Structures
- Key macros/constants: `UBSAN_SIGNALS_STANDALONE_H`.

## Control Flow
The header is minimal because the signal logic lives entirely in the implementation file; its role is to let startup code request signal-handler installation.

## Dependencies
Important compile/runtime gates: `UBSAN_SIGNALS_STANDALONE_H`.

## Integration Points
It connects the standalone bootstrap units to the signal-interceptor implementation.

## Risks
The main risk is assuming this API does something on every platform; the implementation intentionally no-ops on some targets.

## Test/Build Signals
Its signal is straightforward compile-time linkage between startup and signal setup code.
