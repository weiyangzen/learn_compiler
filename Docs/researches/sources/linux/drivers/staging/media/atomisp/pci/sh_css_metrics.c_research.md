# Research: sources/linux/drivers/staging/media/atomisp/pci/sh_css_metrics.c

## Purpose
`sh_css_metrics.c` collects lightweight runtime metrics for CSS frame processing and optional program-counter histograms for ISP/SP execution.

## Important APIs/Data Structures
It exports the global `struct sh_css_metrics sh_css_metrics` and implements `sh_css_metrics_start_frame()`, `sh_css_metrics_enable_pc_histogram()`, `sh_css_metrics_start_binary()`, and `sh_css_metrics_sample_pcs()`. Internal state tracks whether histograms are enabled and which ISP/SP histogram objects are active.

## Control Flow
Frame start increments `num_frames`. Enabling histograms only flips a boolean. Starting a binary sets active histogram pointers, lazily allocates `run`, `stall`, and `msink` arrays sized to ISP/SP PMEM depth, clears them, and links the binary metrics into the global list. Sampling reads ISP PC and sink registers, treats non-`0x7FF` sink values as stalls, and increments the corresponding PC bucket; SP sampling code is compiled but disabled by `&& 0`.

## Dependencies
The file includes assert support, metrics definitions, SP/ISP register interfaces, and `sh_css_internal.h`. It relies on `ISP_PMEM_DEPTH`, `SP_PMEM_DEPTH`, `isp_ctrl_load()`, `sp_ctrl_load()`, and Linux allocation through `kvmalloc()`.

## Integration Points
Pipeline/binary execution code can call start/sample hooks to build per-binary metrics. The global metrics list exposes collected frame and histogram data to diagnostics or debug paths.

## Risks
`make_histogram()` can leak partially allocated arrays if allocation of `stall` or `msink` fails after `run` succeeds. PC values read from hardware are used directly as array indexes with no bounds check. SP histogram sampling is disabled, so callers may expect data that never changes.

## Test/Build Signals
Build validation requires PMEM depth constants and register accessors. Runtime validation should toggle histogram collection, run a binary, sample PCs, and inspect frame and histogram counters. No local test harness is present.
