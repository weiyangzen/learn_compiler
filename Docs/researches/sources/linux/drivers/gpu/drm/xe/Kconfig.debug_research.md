# Research: sources/linux/drivers/gpu/drm/xe/Kconfig.debug

## Purpose
This file defines expert-only debugging and self-test configuration for the Xe DRM driver. It controls warning-as-error builds, additional debug instrumentation, KUnit tests, GuC debug tracking, memory/debug exposure, and userptr invalidation error injection.

## Important APIs/data structures
Key symbols are `DRM_XE_WERROR`, `DRM_XE_DEBUG`, `DRM_XE_DEBUG_VM`, `DRM_XE_DEBUG_SRIOV`, `DRM_XE_DEBUG_MEMIRQ`, `DRM_XE_DEBUG_MEM`, `DRM_XE_KUNIT_TEST`, `DRM_XE_DEBUG_GUC`, and `DRM_XE_USERPTR_INVAL_INJECT`.

## Control flow
Most options default to disabled and are intended for developers. `DRM_XE_WERROR` adds `-Werror` through the Makefile but is blocked under `COMPILE_TEST`. `DRM_XE_KUNIT_TEST` depends on Xe, KUnit, and debugfs and defaults to `KUNIT_ALL_TESTS`. `DRM_XE_DEBUG_GUC` depends on general Xe debug and selects `STACKDEPOT`.

## Dependencies
The file depends on the parent `DRM_XE` and `EXPERT` menu context. Individual options depend on `!COMPILE_TEST`, `KUNIT`, `DEBUG_FS`, `DRM_GPUSVM`, and debug symbols as appropriate.

## Integration points
The Makefile consumes `DRM_XE_WERROR` and `DRM_XE_KUNIT_TEST`. Driver code uses these symbols to enable additional checks, debug logging, memory interrupt diagnostics, SR-IOV diagnostics, GuC fast-request stack tracking, and userptr invalidation fault injection.

## Risks
Debug options can change timing, memory usage, and ABI/test behavior. `DRM_XE_DEBUG_MEM` intentionally exposes object location through UAPI for testing, so it should not be enabled casually. `DRM_XE_WERROR` can break broad build coverage if enabled in unsuitable configurations.

## Test/build signals
Build signals include Xe with and without each debug option, KUnit module/built-in coverage, and `WERROR` header-test behavior. Runtime signals include KUnit execution, debugfs availability, GuC debug logs, and injected invalidation error paths.
