# Research: sources/linux/tools/testing/nvdimm/libnvdimm_test.c

## Purpose
This file stamps the libnvdimm test module with the nfit test watermark.

## Important APIs/data structures
- `nfit_test_watermark(libnvdimm)` marks the module as harness-built.

## Control flow
There is no hand-written runtime control flow. The macro expands to the watermark behavior supplied by `watermark.h`.

## Dependencies
It depends on Linux module/printk headers and `watermark.h`.

## Integration points
`Kbuild` appends this object to `libnvdimm-y` after production libnvdimm objects. This makes the core test module identifiable to nfit test loading and diagnostics.

## Risks
Macro or naming changes in the watermark layer are the primary risk.

## Test/build signals
Build success shows the watermark hook remains compatible. Runtime signal is the watermark emitted or registered by the macro.
