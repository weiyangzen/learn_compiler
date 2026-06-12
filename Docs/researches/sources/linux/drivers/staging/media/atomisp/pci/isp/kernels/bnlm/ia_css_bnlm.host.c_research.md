# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/bnlm/ia_css_bnlm.host.c

## Purpose
This file encodes Bayer Non-Linear Mean public configuration into VMEM and DMEM firmware parameter layouts and provides debug tracing.

## Important APIs/Data Structures
It implements `ia_css_bnlm_vmem_encode()`, `ia_css_bnlm_encode()`, and `ia_css_bnlm_debug_trace()`. Internal static division approximation tables feed VMEM LUT generation. `bnlm_lut_encode()` builds vectorized threshold/value LUTs.

## Control Flow
`bnlm_lut_encode()` asserts LUT size and monotonic thresholds, zeroes the full vector storage, copies the first block, then replicates entries across vector blocks. VMEM encode builds nine public LUTs, detail thresholds, match-quality indexes, division approximation LUT/intercepts, and powers-of-two. DMEM encode copies scalar radial and exponential parameters. Debug tracing prints scalar public fields.

## Dependencies
It includes `type_support.h`, `ia_css_bnlm.host.h`, optional `ia_css_debug.h`, and `assert_support.h`.

## Integration Points
Generated parameter code includes this host header and can call BNLM encoders for binaries exposing BNLM DMEM/VMEM offsets. `ia_css_types.h` exposes BNLM config through kernel type includes where used.

## Risks
The LUT encoder relies on assertions for size and monotonicity; production builds without assertions may not guard bad tables. Replication logic starts copying thresholds at index 1 in later blocks, so firmware expectations must match this layout exactly. Debug omits LUT contents.

## Test/Build Signals
Build validates VMEM constants and BNLM parameter types. Runtime validation is BNLM image quality, absence of assertion failures for tuning tables, and correct VMEM table behavior.
