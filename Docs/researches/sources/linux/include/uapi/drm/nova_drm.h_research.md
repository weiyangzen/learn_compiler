# Research: sources/linux/include/uapi/drm/nova_drm.h

## Purpose

`nova_drm.h` defines a minimal, explicitly unstable DRM UAPI for the Nova driver while that driver is still in development. The header warns that it is for testing infrastructure and should not be treated as a stable userspace ABI. Current functionality is limited to querying a VRAM BAR size parameter and creating/querying GEM objects.

## Important APIs and Data Structures

The only defined getparam selector is `NOVA_GETPARAM_VRAM_BAR_SIZE`, which returns the VRAM BAR size in bytes through `struct drm_nova_getparam`. That structure has a 64-bit `param` selector and 64-bit `value`.

GEM allocation uses `struct drm_nova_gem_create`, which returns a 32-bit handle and accepts a 64-bit size. Metadata query uses `struct drm_nova_gem_info`, taking a handle and returning the object size. Both structures include 32-bit padding that should be zero.

The ioctl IDs are `DRM_NOVA_GETPARAM`, `DRM_NOVA_GEM_CREATE`, and `DRM_NOVA_GEM_INFO`. The `DRM_IOCTL_NOVA_*` constants are intentionally placed in an anonymous enum rather than preprocessor defines so Rust bindgen can resolve them.

## Control Flow

A test client opens the Nova DRM node, optionally queries `NOVA_GETPARAM_VRAM_BAR_SIZE`, creates a GEM object with `DRM_IOCTL_NOVA_GEM_CREATE`, and can later query that object's size with `DRM_IOCTL_NOVA_GEM_INFO`. The header does not define command submission, mmap-offset retrieval, synchronization, VM management, placement policy, CPU prep/fini, or context lifecycle. Any such behavior must come from other driver infrastructure or future ABI additions, not this file.

## Dependencies

The header includes `drm.h` for ioctl encoding and UAPI types. It depends on generic DRM GEM handle semantics and on userspace respecting Linux ioctl ABI layout. The comment references ongoing upstream discussion, but the file itself contains no external include beyond `drm.h`.

## Integration Points

The immediate integration point is driver bring-up and test infrastructure. The Rust-bindgen enum detail suggests Nova is expected to integrate with Rust-side kernel or userspace tooling. GEM create/info gives a narrow allocation surface for tests that need DRM object handles. The VRAM BAR query can support early memory-management tests or feature gating.

## Risks

The largest risk is treating this header as stable despite its explicit disclaimer. Any consumer outside tests may break as the driver evolves. The ABI currently lacks many mechanisms that production DRM GPU userspace normally expects, including mmap offsets, synchronization, command submission, VM binding, and detailed capability discovery. Since GEM create takes only size and returns only a handle, placement, CPU visibility, and cache behavior are unspecified here. Padding must still be zero to preserve future compatibility.

## Test and Build Signals

Build signals include successful inclusion from C and C++ and correct bindgen resolution of the enum ioctl constants. Runtime tests can only smoke-test getparam, GEM create, and GEM info. Useful negative tests include unknown parameter rejection, invalid handle rejection for GEM info, zero or unaligned size behavior as implemented by the driver, and nonzero padding rejection. Because the UAPI is unstable, tests should be kept close to the driver revision they validate rather than used as long-term ABI guarantees.
