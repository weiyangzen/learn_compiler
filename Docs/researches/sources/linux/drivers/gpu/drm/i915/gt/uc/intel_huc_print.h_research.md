# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_huc_print.h

## Purpose

This header defines HuC-prefixed logging macros. It gives HuC code a consistent way to log through GT-scoped i915 logging helpers while automatically adding the `HuC:` subsystem prefix.

## Important APIs/Data Structures

The base macro is `huc_printk(_huc, _level, _fmt, ...)`, which expands to `gt_<level>(huc_to_gt(_huc), "HuC: " _fmt, ...)`. Convenience macros include `huc_err`, `huc_warn`, `huc_notice`, `huc_info`, `huc_dbg`, and `huc_probe_error`.

## Control Flow

There is no runtime control flow beyond macro expansion. HuC implementation files call the severity-specific macros, and the macros route messages through the GT associated with the HuC object.

## Dependencies

The header depends on `gt/intel_gt.h` for `huc_to_gt` context access and `gt/intel_gt_print.h` for the GT logging macros.

## Integration Points

`intel_huc.c` and `intel_huc_fw.c` use these macros for initialization, authentication, timeout, parse, and firmware-load diagnostics. The macros align HuC logs with the rest of GT/uC logging.

## Risks

The macros evaluate `_huc` through `huc_to_gt`, so callers must pass a valid HuC pointer. Format strings should include trailing newlines where expected by the GT logging API. Because this is macro-based, type checking is limited to the expanded logging call.

## Test/Build Signals

Compile failures would indicate missing `huc_to_gt` or GT print helper visibility. Runtime signals are consistent `HuC:` prefixes in probe, info, warning, debug, and error logs.
