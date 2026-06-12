# Research: sources/linux/include/asm-generic/error-injection.h

## Purpose
Defines generic error-injection metadata helpers for annotating functions that may be fault-injected.

## Important APIs/Data Structures
- Inline functions: `ALLOW_ERROR_INJECTION`.
- Macros and aliases: `ALLOW_ERROR_INJECTION(fname, _etype)`, `ALLOW_ERROR_INJECTION(fname, _etype)`.
- Data declarations: struct `error_injection_entry`, struct `pt_regs`.

## Control Flow
Callers enter through the inline helpers (`ALLOW_ERROR_INJECTION()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Configuration branches visible here include `CONFIG_FUNCTION_ERROR_INJECTION`. Error paths are encoded as negative errno-style values where the fallback cannot complete the requested architecture operation.

## Dependencies
- Includes: None visible in this header.
- Configuration symbols: `CONFIG_FUNCTION_ERROR_INJECTION`.

## Integration Points
It integrates with driver I/O paths where address-space ordering, endian handling, and resource lifetime must match the architecture contract. Integration is mainly through macro aliases consumed by generic kernel headers, inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- The main risk is treating this fallback as universally correct: many asm-generic headers are defaults that an architecture may need to override for correctness or performance.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Build matrices should toggle visible configuration branches such as `CONFIG_FUNCTION_ERROR_INJECTION`.
- Driver probe tests, sparse address-space checking, and boot tests on platforms using generic I/O accessors are the practical signals.
