# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/gc/gc_2/ia_css_gc2.host.h

## Purpose
This host interface header belongs to the `gc/gc_2` atomisp ISP kernel area and documents the host-side contract for gamma correction. It declares `ia_css_yuv2rgb_encode`, `ia_css_rgb2yuv_encode`, `ia_css_r_gamma_vamem_encode`, `ia_css_g_gamma_vamem_encode`, `ia_css_b_gamma_vamem_encode`, `ia_css_yuv2rgb_dump`, `ia_css_rgb2yuv_dump`, `ia_css_rgb_gamma_table_debug_dtrace`. The in-file comments identify this surface as: __IA_CSS_GC2_HOST_H

## Important APIs and Data Structures
- Function declarations: `ia_css_yuv2rgb_encode`, `ia_css_rgb2yuv_encode`, `ia_css_r_gamma_vamem_encode`, `ia_css_g_gamma_vamem_encode`, `ia_css_b_gamma_vamem_encode`, `ia_css_yuv2rgb_dump`, `ia_css_rgb2yuv_dump`, `ia_css_rgb_gamma_table_debug_dtrace`.
- Macros/constants: `ia_css_yuv2rgb_debug_dtrace`, `ia_css_rgb2yuv_debug_dtrace`, `ia_css_r_gamma_debug_dtrace`, `ia_css_g_gamma_debug_dtrace`, `ia_css_b_gamma_debug_dtrace`.

## Control Flow
- This header contributes declarations only; runtime control flow is in the matching host implementation that includes it.

## Dependencies
- Direct includes: `ia_css_gc2_types.h`, `ia_css_gc2_param.h`, `ia_css_gc2_table.host.h`.
- Includes that are also in this work item by basename: `ia_css_gc2_types.h`, `ia_css_gc2_param.h`, `ia_css_gc2_table.host.h`.
- Notable compile-time symbols referenced: `IA_CSS_NO_DEBUG`.

## Integration Points
- Integrated by host implementation files and by any kernel registration code that needs the declared encode/dump/debug helpers.
- Same-directory companions in this work item: `ia_css_gc2.host.c`, `ia_css_gc2_param.h`, `ia_css_gc2_table.host.c`, `ia_css_gc2_table.host.h`, `ia_css_gc2_types.h`.

## Risks
- Macro constants may encode table sizes, fractional precision, or hardware limits; consumers must be rebuilt and validated if they change.

## Test and Build Signals
- Source size: 72 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
