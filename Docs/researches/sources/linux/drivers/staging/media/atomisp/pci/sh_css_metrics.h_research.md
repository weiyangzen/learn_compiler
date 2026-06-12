# Research: sources/linux/drivers/staging/media/atomisp/pci/sh_css_metrics.h

## Purpose
`sh_css_metrics.h` declares CSS metrics data structures and metric collection hooks.

## Important APIs/Data Structures
The key structures are `sh_css_pc_histogram` with `run`, `stall`, and `msink` arrays, `sh_css_binary_metrics` with ISP/SP histograms and a linked-list pointer, `ia_css_frame_metrics`, and aggregate `sh_css_metrics`. It declares the global `sh_css_metrics` and four metric functions for enabling histograms, starting frames/binaries, and sampling PCs.

## Control Flow
The header has no implementation control flow. It defines the expected lifecycle: enable collection, start a frame, start a binary to select metric storage, then sample PCs while the binary runs.

## Dependencies
It includes `<type_support.h>` and then `"ia_css_types.h"` after the struct declarations because `ia_css_binary.h` depends on this metrics header. This ordering is an explicit circular-dependency accommodation.

## Integration Points
`ia_css_binary`-related code can embed or reference `sh_css_binary_metrics`, while runtime/debug code can access the global aggregate. The implementation in `sh_css_metrics.c` fills the declared structures.

## Risks
The structures expose raw pointers without ownership annotations; consumers need to respect that allocation is lazy and done by the metrics implementation. The include-order note signals fragile header dependencies.

## Test/Build Signals
The primary build signal is that headers depending on both metrics and binary types compile without cycles. Runtime signals come from histogram allocation and sampling in `sh_css_metrics.c`.
