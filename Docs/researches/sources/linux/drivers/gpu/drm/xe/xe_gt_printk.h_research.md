# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_printk.h

## Purpose
`xe_gt_printk.h` provides GT-scoped logging and DRM printer helpers that prefix messages with the GT id and route output through the owning tile/device logging infrastructure.

## Important APIs and Data Structures
Macros include `xe_gt_printk`, `xe_gt_err`, `xe_gt_err_once`, `xe_gt_err_ratelimited`, `xe_gt_warn`, `xe_gt_notice`, `xe_gt_info`, `xe_gt_dbg`, and GT-specific WARN wrappers. Inline helpers construct `drm_printer` instances: `xe_gt_err_printer`, `xe_gt_info_printer`, and `xe_gt_dbg_printer`.

## Control Flow
Normal macros expand to tile-level print calls with `"GT%u: "` prefixes. DRM printer callbacks accept a `va_format` and forward it to GT error, info, or debug logging; the debug printer preserves origin information through a tile debug printer.

## Dependencies
The header depends on `xe_gt_types.h` and `xe_tile_printk.h`, and assumes DRM printer types are visible through included headers in consumers.

## Integration Points
Used throughout the GT, GSC, MCR, and SR-IOV PF code for consistent log prefixes. SR-IOV PF config uses the GT printers to dump KLV payloads on errors or debug builds.

## Risks
Macros evaluate the GT expression enough that callers should pass stable pointers. WARN wrappers must preserve GT prefix formatting. Printer callbacks rely on `p->arg` being the correct `struct xe_gt`.

## Test and Build Signals
Build coverage is broad because many files include these macros. Runtime validation is log output consistently tagged with `GT<id>` and printer-based dumps appearing at the intended severity.
