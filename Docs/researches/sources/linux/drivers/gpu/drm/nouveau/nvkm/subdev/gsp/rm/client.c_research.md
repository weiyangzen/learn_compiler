# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/client.c

## Purpose
`client.c` manages GSP-RM client object construction and destruction around the versioned RM API.

## Important APIs/Data Structures
`nvkm_gsp_client_ctor` allocates a client ID from `gsp->client_id.idr`, initializes object ownership and event list, then calls `gsp->rm->api->client->ctor`. `nvkm_gsp_client_dtor` frees the RM root object, removes the IDR entry, and clears `client->gsp`.

## Control Flow
Construction fails early if RM is absent, reserves an ID, initializes client state, then delegates version-specific allocation. If allocation fails, it runs the destructor path. Destruction is idempotent when `client->gsp` is null.

## Dependencies
It depends on RM public/private structures, IDR allocation, mutex protection, RM handle macros, and versioned client APIs.

## Integration Points
Every RM object allocation is rooted in an `nvkm_gsp_client`, so this file anchors the RM object hierarchy.

## Risks
Leaked or duplicate client IDs cause handle conflicts. Freeing an RM object while events remain attached can affect notification paths, so event list ownership matters.

## Test/Build Signals
Runtime signals are successful client root allocation, IDR removal on teardown, and no stale RM handles after destruction.
