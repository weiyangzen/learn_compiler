# Research: sources/linux/drivers/gpu/drm/i915/gem/selftests/mock_context.h

## Purpose
This header exposes context-construction helpers used by GEM selftests.

## Important APIs/Data Structures
It declares `mock_init_contexts()`, `mock_context()`, `mock_context_close()`, `live_context()`, `kernel_context()`, and `kernel_context_close()`. It forward-declares file, device, engine, and address-space types.

## Control Flow
There is no runtime flow in the header. It provides the shared interface implemented by `mock_context.c`.

## Dependencies
Dependencies are intentionally minimal: only forward declarations are used, so callers do not need full context internals from this header.

## Integration Points
The header integrates mock and live context helpers into selftest files that need context execution, PPGTT-backed address spaces, or file-private registration.

## Risks
Prototype drift from the implementation would break builds. Callers are responsible for choosing the correct close helper for the context type they create.

## Test/Build Signals
Build signals are successful inclusion by selftests and matching function definitions. Runtime signals are covered by the caller tests that create and close contexts through these declarations.
