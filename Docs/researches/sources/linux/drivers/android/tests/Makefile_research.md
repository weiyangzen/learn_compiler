# Research: sources/linux/drivers/android/tests/Makefile

## Purpose
This Makefile fragment wires Android driver tests into Kbuild. In the listed scope it only registers the Binder allocator KUnit object.

## Important APIs/Data Structures
- `obj-$(CONFIG_ANDROID_BINDER_ALLOC_KUNIT_TEST) += binder_alloc_kunit.o`: conditional object inclusion for the allocator test module.

## Control Flow
There is no runtime flow. At build time, enabling `CONFIG_ANDROID_BINDER_ALLOC_KUNIT_TEST` causes `binder_alloc_kunit.o` to be compiled and linked into the kernel or test module according to Kbuild rules.

## Dependencies
- Kbuild conditional object syntax.
- The `binder_alloc_kunit.c` test implementation.

## Integration Points
- Serves as the build hook that makes the allocator tests visible to the kernel KUnit framework.
- Depends on the corresponding config symbol being defined elsewhere in kernel configuration.

## Risks
- Scope is intentionally narrow; if more Android driver tests are added without updating this file they will not build.
- Build-only wiring means errors here show up as missing tests rather than driver runtime failures.

## Test/Build Signals
- The file itself is the build signal: it shows that allocator tests are optional and gated by `CONFIG_ANDROID_BINDER_ALLOC_KUNIT_TEST`.
