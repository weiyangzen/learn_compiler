# Research: sources/linux/tools/testing/nvdimm/pmem_test.c

## Purpose
This file stamps the pmem test module with the nfit test watermark.

## Important APIs/data structures
- `nfit_test_watermark(pmem)` is the only substantive macro invocation.

## Control flow
There is no local runtime control flow beyond the macro-generated watermark behavior.

## Dependencies
It depends on Linux module/printk headers and `watermark.h`.

## Integration points
`Kbuild` appends this object to `nd_pmem-y`, making the pmem test module identifiable as part of the nfit harness.

## Risks
The file depends entirely on the watermark macro remaining available and correctly named.

## Test/build signals
Build success confirms compatibility with the watermark helper. Runtime signal comes from the watermark implementation.
