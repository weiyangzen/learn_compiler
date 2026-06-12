# Research: sources/linux/drivers/staging/media/atomisp/pci/gdc_v2_defs.h

## Purpose
This header defines GDC v2 hardware parameters: alignment, scaling interpolation sizes, per-plane array sizes, register indexes, command IDs, and fractional-coordinate bit widths.

## Important APIs/data structures
macros/register constants `HRT_GDC_v2_defs_h_`, `HRT_GDC_IS_V2`, `HRT_GDC_N`, `HRT_GDC_FRAC_BITS`, `HRT_GDC_BLI_FRAC_BITS`, `HRT_GDC_BLI_COEF_ONE`, `HRT_GDC_BCI_COEF_BITS`, `HRT_GDC_BCI_COEF_ONE`, `HRT_GDC_BCI_COEF_MASK`, `HRT_GDC_LUT_BYTES`, and 67 more

## Control flow
There is no executable flow; GDC code and firmware use the constants to size parameter memory and issue scale/warp commands.

## Dependencies
the surrounding AtomISP CSS include tree and hardware register definitions.

## Integration points
Included by matching public/private/host files to keep firmware-facing constants synchronized with host-side register programming.

## Risks
The definitions control parameter memory indexing and coordinate precision. Mismatches can distort images or cause firmware to read/write beyond intended parameter slots.

## Test/build signals
Build signals are successful preprocessing/compilation of dependent CSS host and firmware-interface files. Runtime confidence comes indirectly from hardware bring-up paths that use these constants: correct register programming, expected IRQ/status bits, and no out-of-range array or command-token behavior.
