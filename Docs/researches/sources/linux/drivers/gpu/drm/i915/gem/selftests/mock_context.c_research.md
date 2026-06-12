# Research: sources/linux/drivers/gpu/drm/i915/gem/selftests/mock_context.c

## Purpose
This file constructs mock, live, and kernel GEM contexts for selftests without requiring normal userspace ioctl setup in each test.

## Important APIs/Data Structures
The main functions are `mock_context()`, `mock_context_close()`, `mock_init_contexts()`, `live_context()`, `kernel_context()`, and `kernel_context_close()`. It initializes `struct i915_gem_context`, default engines, context xarray registration, mock PPGTTs, and proto contexts.

## Control Flow
`mock_context()` allocates and initializes a context, optionally creates a named mock PPGTT, installs default engines, and initializes handle/VMA lookup state. `live_context()` creates a proto context for a mock file, converts it to a real context, disables error capture, allocates a file-private context ID, and registers it. `kernel_context()` creates an internal context, optionally replaces the proto VM, and clears bannable/error-capture state before returning it.

## Dependencies
The file depends on file-private DRM state, GEM context internals, mock DRM and mock GTT helpers, default engine construction, proto-context creation, and xarray allocation.

## Integration Points
It is used by many live selftests to obtain contexts tied to mock files or kernel-only execution. It integrates with context close/release work, engine tables, VM references, and file-private context registration.

## Risks
Context initialization mirrors internal driver invariants; missing a new field in this helper could make selftests diverge from production context creation. Error paths must drop VM references and free partially initialized contexts.

## Test/Build Signals
Build signals include access to context internals and mock helpers. Runtime pass signals are non-NULL/mock contexts, valid live/kernel contexts, successful xarray registration for live contexts, and clean close through `context_close()`.
