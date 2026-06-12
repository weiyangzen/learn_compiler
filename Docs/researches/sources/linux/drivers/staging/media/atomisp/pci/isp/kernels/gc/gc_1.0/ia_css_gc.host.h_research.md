# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/gc/gc_1.0/ia_css_gc.host.h

## Purpose
This host interface header belongs to the `gc/gc_1.0` atomisp ISP kernel area and documents the host-side contract for gamma correction. It declares `ia_css_gc_encode`, `ia_css_gc_vamem_encode`, `ia_css_ce_encode`, `ia_css_gc_dump`, `ia_css_ce_dump`, `ia_css_gc_debug_dtrace`, `ia_css_ce_debug_dtrace`. The in-file comments identify this surface as: __IA_CSS_GC_HOST_H

## Important APIs and Data Structures
- Function declarations: `ia_css_gc_encode`, `ia_css_gc_vamem_encode`, `ia_css_ce_encode`, `ia_css_gc_dump`, `ia_css_ce_dump`, `ia_css_gc_debug_dtrace`, `ia_css_ce_debug_dtrace`.

## Control Flow
- This header contributes declarations only; runtime control flow is in the matching host implementation that includes it.

## Dependencies
- Direct includes: `ia_css_gc_param.h`, `ia_css_gc_table.host.h`.
- Includes that are also in this work item by basename: `ia_css_gc_param.h`, `ia_css_gc_table.host.h`.
- Notable compile-time symbols referenced: `IA_CSS_NO_DEBUG`.

## Integration Points
- Integrated by host implementation files and by any kernel registration code that needs the declared encode/dump/debug helpers.
- Same-directory companions in this work item: `ia_css_gc.host.c`, `ia_css_gc_param.h`, `ia_css_gc_table.host.c`, `ia_css_gc_table.host.h`, `ia_css_gc_types.h`.

## Risks
- Main risk is contract drift: declarations and layout comments can diverge from the host implementation or firmware expectations.

## Test and Build Signals
- Source size: 58 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
