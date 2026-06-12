# Research: sources/linux/drivers/gpu/drm/renesas/rcar-du/rcar_du_regs.h

## Purpose
This header is the register map for the R-Car Display Unit core. It assigns offsets and bit fields for display control, timing generation, plane setup, capture, palette, external sync, dual-output routing, and color conversion blocks used by the R-Car DU driver.

## Important APIs and Data Structures
There are no functions or structs. The public surface is a dense set of preprocessor constants and helper macros such as `DU0_REG_OFFSET`, `DSYSR_*`, `DSSR_*`, `PnMR_*`, `PnDDCR*`, `ESCR_*`, `DORCR_*`, and `DIDSR_*`. Several macros are parameterized, including `DSSR_DFB(n)`, `DPPR_DPE(n)`, `DPPR_DPS(n, p)`, `DVCSR_VCnFB_MASK(n)`, `PnDSA_MASK`, and output-clock selection helpers.

## Control Flow
The file has no executable control flow. Runtime behavior is created by other DU modules choosing values from these macros and writing them through MMIO accessors.

## Dependencies
The definitions assume kernel bit helpers such as `BIT()` are visible through including code. They are hardware-contract constants for the R-Car DU register layout and do not include Linux headers directly.

## Integration Points
CRTC, plane, routing, LVDS, DSI, HDMI, and VSP-related R-Car DU code uses this header to program timing registers, plane source buffers, display enable state, external synchronization, and output routing. It is the shared vocabulary between mode-setting code and the hardware.

## Risks
The main risks are silent hardware misconfiguration from incorrect bit positions, SoC-generation differences encoded in shared names, and macros that shift by a caller-provided plane or channel index. Several protected registers require magic code fields such as `DEFR_CODE`; missing those fields in writes can make updates ineffective.

## Test and Build Signals
Build coverage comes from compiling the R-Car DU driver paths that include this header. Runtime signals are display bring-up, plane scanout, sync polarity, external clock selection, and dual-output routing behavior on supported R-Car SoCs.
