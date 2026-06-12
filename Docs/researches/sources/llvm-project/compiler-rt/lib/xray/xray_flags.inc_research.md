# Research: sources/llvm-project/compiler-rt/lib/xray/xray_flags.inc

## Purpose

`xray_flags.inc` is the authoritative macro list for global XRay runtime options and deprecated compatibility flags.

## Important APIs and Data Structures

The file requires `XRAY_FLAG` and defines fields including `patch_premain`, `xray_logfile_base`, `xray_mode`, `xray_page_size_override`, deprecated basic-mode options, and deprecated FDR options.

## Control Flow

It is included to generate `Flags` fields, default assignments, and parser registrations. The parsed values then influence runtime initialization, patching, log file naming, mode selection, and compatibility fallback into mode-specific flags.

## Dependencies

It depends on the includer defining `XRAY_FLAG` and supporting types such as `bool`, `const char *`, `uptr`, and `int`.

## Integration Points

`xray_flags.h` and `xray_flags.cpp` include it. `xray_init.cpp` reads `patch_premain`. `xray_interface.cpp` reads `xray_page_size_override`. FDR and profiling initializers read `xray_mode`; FDR also reads deprecated `xray_fdr_log_*` fields.

## Risks

Deprecated fields remain behaviorally relevant, so removing or renaming them can break legacy configurations. Invalid `xray_page_size_override` values cause patching failure. `patch_premain` changes initialization timing and can expose early handler setup issues.

## Test and Build Signals

Signals include parser help output, environment override tests, pre-main patching tests, file-name base tests in log writers, and compatibility tests for deprecated naive/FDR flags.
