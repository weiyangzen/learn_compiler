# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/xnr/xnr_3.0/ia_css_xnr3.host.c

## Purpose
Implements XNR3 host encoding for alpha, coring, blending, and ISP2401 VMEM lookup tables.

## Important APIs/Data Structures
Defines `default_xnr3_config` as a bypass-style configuration. `compute_alpha()`, `compute_coring()`, and `compute_blending()` convert public fixed-point values into ISP scales. `ia_css_xnr3_encode()` fills `sh_css_isp_xnr3_params`; `ia_css_xnr3_vmem_encode()` populates repeated lookup vectors `x`, `a`, `b`, and `c`.

## Control Flow
Scalar encoding computes dark/bright channel values, scales per-filter differences by a rounded power-of-two adjustment, clamps diffs to vector element range, and stores blending as a negative ISP fixed-point strength. VMEM encoding clears vectors, asserts the lookup `x` table is ascending, then repeats 16 lookup entries across four 16-element blocks.

## Dependencies
Uses Linux `roundup_pow_of_two`, CSS math/type helpers, `ISP_VEC_ELEMBITS`, `ISP_VEC_NELEMS`, clamps, and XNR3 parameter/type headers.

## Integration Points
Used by ISP2401 XNR3 parameter upload for chroma noise reduction.

## Risks
The lookup tables are hard-coded and rely on vector shuffle behavior. Sigma below `XNR_MIN_SIGMA` saturates alpha. Blending sign convention is inverted between host and ISP.

## Test/Build Signals
Build validates fixed-point constants. Runtime tests should cover zero/bypass, max sigma/coring/blending, and VMEM table integrity.
