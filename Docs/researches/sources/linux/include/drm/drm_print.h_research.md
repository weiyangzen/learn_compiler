# Research: sources/linux/include/drm/drm_print.h

## Purpose
`drm_print.h` defines DRM logging and printer infrastructure, allowing common diagnostic code to target printk/dev_printk, debugfs `seq_file`, devcoredump buffers, line-numbered output, and DRM debug categories.

## Important APIs/Data Structures
Important pieces include `extern unsigned long __drm_debug`, `enum drm_debug_category`, `struct drm_printer`, `struct drm_print_iterator`, printer constructors such as `drm_coredump_printer()`, `drm_seq_file_printer()`, `drm_info_printer()`, `drm_dbg_printer()`, `drm_err_printer()`, and `drm_line_printer()`, plus `drm_printf()`, `drm_puts()`, register/bit/hex dump helpers, and many logging macros. Device-centric macros include `drm_info()`, `drm_warn()`, `drm_err()`, category debug macros, ratelimited debug, and DRM-specific WARN wrappers.

## Control Flow
Callers construct a `drm_printer` with function pointers and context, then shared diagnostic code emits through `drm_printf()` or `drm_puts()`. Debug macros route through dynamic debug when configured or through bit tests against `__drm_debug`. Deprecated `DRM_*` and `DRM_DEV_*` macros remain as compatibility layers over preferred device or DRM-device logging.

## Dependencies
The header depends on compiler attributes, printk, devices, dynamic debug, DRM core names, and `drm_device`. Coredump printers depend on iterator state for partial reads.

## Integration Points
This is a cross-cutting debugging interface used by DRM core and drivers, debugfs show functions, devcoredump generation, KMS state dumps, and category-filtered runtime logging.

## Risks
Dynamic debug and `drm.debug` paths differ, so category enablement can surprise tests. Coredump printer examples warn about O(N^2) behavior for naive partial rendering. Deprecated macros may persist in old code, but new code should prefer `drm_*` or `dev_*` forms.

## Test/Build Signals
Compile coverage should include dynamic debug enabled/disabled and debugfs/devcoredump users. Runtime checks should verify category filtering, printer output targets, line prefixing, ratelimiting, once-only macros, and device-specific WARN formatting.
