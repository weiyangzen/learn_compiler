# Research: sources/linux/drivers/gpu/drm/ttm/tests/ttm_mock_manager.h

## Purpose
This header declares the mock resource manager types and lifecycle functions used by TTM KUnit validation tests.

## Important APIs/Data Structures
`struct ttm_mock_manager` embeds `struct ttm_resource_manager`, a `struct gpu_buddy`, a default page size, and a mutex protecting mock BO allocations. `struct ttm_mock_resource` embeds `struct ttm_resource`, stores allocated buddy blocks, and records allocation flags. Declared functions initialize/finalize good, bad, and busy managers for arbitrary memory types.

## Control Flow
The header contains declarations only. Callers create managers by passing a `ttm_device`, memory type, and size, then free them through the matching fini helper. The good manager has a dedicated fini function; bad and busy managers share `ttm_bad_manager_fini()`.

## Dependencies
It includes `linux/gpu_buddy.h` and relies on TTM resource manager declarations supplied by including source files.

## Integration Points
The header is included by `ttm_mock_manager.c` and `ttm_bo_validate_test.c`. It exposes mock manager internals so tests can reason about manager behavior while still going through normal TTM manager registration APIs.

## Risks
Because the header exposes concrete struct layout, tests may become coupled to implementation details such as GPU buddy block lists or mutex placement. It also assumes test-private memory types are registered by callers consistently.

## Test/Build Signals
Compilation of BO validation tests depends on this header. It has no standalone runtime signal.
