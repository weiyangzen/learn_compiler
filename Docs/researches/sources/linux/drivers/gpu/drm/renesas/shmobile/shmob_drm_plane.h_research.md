# Research: sources/linux/drivers/gpu/drm/renesas/shmobile/shmob_drm_plane.h

## Purpose
This header exposes the SH Mobile DRM plane factory used by the rest of the SH Mobile KMS code. It deliberately keeps the plane implementation private and only publishes the creation API.

## Important APIs/data structures
The header forward-declares `struct drm_plane` and `struct shmob_drm_device`, then declares `shmob_drm_plane_create(struct shmob_drm_device *sdev, enum drm_plane_type type, unsigned int index)`. The returned object is a standard DRM plane pointer, while the implementation-side `struct shmob_drm_plane` remains private in `shmob_drm_plane.c`.

## Control flow
There is no executable control flow in the header. Callers include it, pass the SH Mobile DRM device, desired DRM plane type, and LCDC plane index into `shmob_drm_plane_create()`, and receive either a plane pointer or an encoded error pointer from the implementation.

## Dependencies
The declaration depends on DRM's `enum drm_plane_type` being visible at use sites. The file itself uses only forward declarations, minimizing header coupling to the larger DRM and SH Mobile internals.

## Integration points
The integration boundary is the KMS setup path that creates primary and overlay planes before wiring them to CRTCs. This header is the stable local contract between plane implementation and SH Mobile display pipeline construction.

## Risks
The header does not document valid `index` ranges or supported plane types; misuse is caught only by implementation behavior and hardware side effects. Because the function returns `struct drm_plane *`, callers must handle `ERR_PTR` failures correctly.

## Test/build signals
Successful build of users of this header validates that the declaration matches the implementation. Runtime validation is indirect: KMS initialization should create the expected primary/overlay planes without error and expose them through DRM plane enumeration.
