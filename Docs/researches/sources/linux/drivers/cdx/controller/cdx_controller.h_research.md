# Research: sources/linux/drivers/cdx/controller/cdx_controller.h

## Purpose
This header declares the transport-facing controller helpers used to coordinate RPMsg bring-up and teardown around the generic CDX controller object.

## Important APIs/data structures
- `cdx_rpmsg_post_probe()`
- `cdx_rpmsg_pre_remove()`
- `cdx_rpmsg_send()`
- `cdx_setup_rpmsg()`
- `cdx_destroy_rpmsg()`
- Declaration of `cdx_rpmsg_read_resp()`, although no definition appears in the listed subset.

## Control flow
- `cdx_controller.c` uses these declarations to start transport setup in probe and to unregister/quiesce transport during remove.
- `cdx_rpmsg.c` provides the actual transport implementation for most declared helpers.

## Dependencies
- Includes public CDX bus types and the MCDI helper header.
- Requires `struct platform_device` and `struct cdx_mcdi` from included headers/transitive includes.

## Integration points
- Defines the narrow contract between the controller’s platform-driver logic and the RPMsg/MCDI transport layer.
- The unused `cdx_rpmsg_read_resp()` declaration suggests either planned extension or an external definition outside the subset.

## Risks
- The stale declaration for `cdx_rpmsg_read_resp()` is a maintenance signal; if no implementation exists elsewhere, it can confuse readers about the transport API surface.
- This header relies on transitive includes for some types, which keeps it lightweight but less self-contained.

## Test/build signals
- Compile success across `cdx_controller.c` and `cdx_rpmsg.c` is the direct signal.
- Any mismatch between declarations and implementations will surface as compiler or linker errors.
