# Research: sources/linux/drivers/gpu/drm/i915/selftests/mock_request.h

## Purpose
This header declares mock request utilities for i915 selftests.

## Important APIs/data structures
`mock_request()` returns an `i915_request *` for a supplied engine, GEM context, and artificial delay. `mock_cancel_request()` attempts to cancel an existing request. It includes the engine and GEM context headers needed for type definitions.

## Control flow
Tests create delayed requests through `mock_request()`, use them in scheduling or fence scenarios, then optionally cancel them through `mock_cancel_request()`.

## Dependencies
The header includes `gt/intel_engine.h` and `gem/i915_gem_context.h`, and forward-declares nothing because it exposes concrete type pointers.

## Integration points
It bridges selftests with the mock engine implementation while preserving request-shaped APIs used by normal i915 code.

## Risks
The delay parameter is only meaningful to the mock engine implementation. Tests must not infer hardware timing behavior from it.

## Test/build signals
Compilation validates that mock request helpers see engine/context types. Runtime signal is predictable request creation and cancellation in mock-engine tests.
