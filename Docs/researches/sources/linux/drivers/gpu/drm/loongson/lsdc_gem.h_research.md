# Research: sources/linux/drivers/gpu/drm/loongson/lsdc_gem.h

## Purpose
Declares Loongson GEM creation, dumb buffer, PRIME import, initialization, and debugfs listing APIs.

## Important APIs/Data Structures
Exposes `lsdc_prime_import_sg_table()`, `lsdc_dumb_create()`, `lsdc_gem_init()`, `lsdc_show_buffer_object()`, and `lsdc_gem_object_create()`.

## Control Flow
No runtime control flow is present.

## Dependencies
Depends on DRM device and GEM headers. Other parameter types are provided through includers or forward declarations from DRM headers.

## Integration Points
Included by the main driver, debugfs, benchmark, and GEM implementation to share GEM entry points.

## Risks
The `lsdc_gem_object_create()` signature exposes domain and reservation details directly, so callers must pass a valid domain and reservation locking context.

## Test/Build Signals
Compile-time signal is driver callbacks resolving to these declarations. Runtime signal is GEM setup and dumb/PRIME paths invoking the declared functions.
