# Research: sources/linux/tools/testing/nvdimm/device_dax_test.c

## Purpose
This file stamps the device-DAX test module with the nfit test watermark.

## Important APIs/data structures
- `nfit_test_watermark(device_dax)` is the only substantive macro invocation.

## Control flow
The file has no local runtime flow beyond macro-generated watermark behavior.

## Dependencies
It depends on Linux module/printk headers and `watermark.h`.

## Integration points
`Kbuild` appends this object to `device_dax-y`, allowing tests and diagnostics to distinguish the harness-built device-DAX module.

## Risks
The only meaningful risk is dependency on the watermark macro contract.

## Test/build signals
Compilation confirms the watermark macro and module headers are available. Runtime indication comes from the watermark implementation.
