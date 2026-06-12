# Research: sources/linux/drivers/gpu/drm/tidss/Makefile

## Purpose
This Makefile defines the composite object list for the TI Keystone Display SubSystem DRM driver and connects it to `CONFIG_DRM_TIDSS`.

## Important APIs/data structures
- `tidss-y` lists the objects linked into `tidss.o`: CRTC, driver core, encoder, KMS, IRQ, plane, scaler coefficients, DISPC, and OLDI support.
- `obj-$(CONFIG_DRM_TIDSS) += tidss.o` builds the composite object when the Kconfig symbol is enabled.

## Control flow
The kernel build system expands `tidss-y` into constituent object files, links them into `tidss.o`, and includes that object as built-in or module depending on `CONFIG_DRM_TIDSS`.

## Dependencies
The file depends on the Kconfig symbol and on all listed source files existing in the same directory. The selected helper libraries in Kconfig provide external DRM symbols used by these objects.

## Integration points
This is the build integration point for `tidss_crtc.c` and related TIDSS modules. Adding a new driver component requires adding its object to `tidss-y`; removing or renaming a source file requires keeping this list synchronized.

## Risks
Object order can matter for init/exit sections or unresolved intra-driver references in some kernel builds, so changes should be deliberate. A missing object here can compile but fail at link time if symbols are referenced by other TIDSS files.

## Test/build signals
Successful `CONFIG_DRM_TIDSS=m` and built-in builds indicate the object list is complete and all TIDSS components link into `tidss.o`.
