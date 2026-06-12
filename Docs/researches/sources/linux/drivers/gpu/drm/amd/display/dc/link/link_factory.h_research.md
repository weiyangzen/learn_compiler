# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/link_factory.h

## Purpose
Declares the public `dc_link` factory API.

## Important APIs/Data Structures
- Declares `link_create(const struct link_init_data *init_params)` and `link_destroy(struct dc_link **link)`.
- Includes `link_service.h`, which defines link initialization and service-facing types.

## Control Flow
- No runtime control flow; behavior is implemented in `link_factory.c`.

## Dependencies
- Consumers must provide valid `link_init_data` and handle null returns on construction failure.
- Destruction expects an allocated link pointer and nulls it after freeing.

## Integration Points
- The link service factory category assigns these functions to `create_link` and `destroy_link`.
- DC initialization uses these APIs to create the link array.

## Risks
- The header exposes only create/destroy, not construction mode details; callers must encode physical versus DPIA through `link_init_data`.
- Passing an already destroyed or null nested pointer to `link_destroy` would be unsafe.

## Test/Build Signals
- Compile success validates declarations against implementation and service table use.
- Functional tests should exercise link allocation and cleanup for physical and DPIA links.
