# Research: sources/linux/drivers/media/platform/amlogic/c3/isp/c3-isp-regs.h

## Purpose

This header defines the C3 ISP register map used by the ISP core, resizer, params, stats, and capture paths. It contains offsets, bit masks, encoded field values, and helper macros for top-level routing, interrupts, image sizes, 3A statistics, Bayer processing, color matrices, display scaler blocks, write memory interfaces, and stats DMA.

## Important APIs/Data Structures

- Top-level macros cover `ISP_TOP_INPUT_SIZE`, `ISP_TOP_FRM_SIZE`, `ISP_TOP_PATH_EN`, `ISP_TOP_PATH_SEL`, `ISP_TOP_DISPIN_SEL`, IRQ enable/clear/status, and module enable registers.
- Image-processing groups include BLC/WB phase and gain registers, demosaic phase offsets, CSC/CCM matrix registers, and post-gamma LUT address/data helpers.
- Resizer/display groups include display crop, output size, PPS scale enable, scaler phase-step registers, 4:4:4-to-4:2:2 control, and luma/chroma scaler coefficient loaders.
- 3A groups include AF/AE/AWB size, block count, coordinate, weight, and mode registers.
- DMA groups include write-MIF channel controls/base addresses and 3A stats DMA base/size registers.

## Control Flow

- The header itself has no executable flow, but it structures how the driver writes hardware: callers combine size/field macros with `c3_isp_write()` for full-register writes or masks with `c3_isp_update_bits()` for read-modify-write updates.
- Core streaming uses the top input/frame/hold size, phase offset, path selection, and IRQ macros.
- Params handlers use the module enable, 3A control, WB/BLC, gamma, CCM, and CSC macros.
- Resizer streaming uses the display path, crop, PPS scaler, coefficient, and output-size macros.
- Stats code uses AF/AE mode controls and stats DMA base/size macros.

## Dependencies

- Requires Linux bit helpers such as `BIT()` and `GENMASK()` through the including C files.
- Depends on the hardware register layout for Amlogic C3 ISP; no runtime discovery exists in this file.
- Its macro names are consumed directly by sibling ISP source files, so renames or field changes affect the entire C3 ISP driver.

## Integration Points

- `c3-isp-core.c` integrates the top-level frame/path/IRQ and phase-offset definitions.
- `c3-isp-params.c` integrates most 3A, BLC, WB, gamma, CCM, and CSC definitions.
- `c3-isp-resizer.c` integrates display path, crop, PPS scale, and scaler coefficient definitions.
- `c3-isp-stats.c` integrates stats DMA and selected AF/AE controls.
- Capture code outside this work item likely uses the WRMIF macros defined here.

## Risks

- Many value macros shift raw arguments without masking, so callers must provide values already valid for the target field width.
- Several registers are written through read-modify-write helpers; incorrect masks can preserve stale bits or clear unrelated hardware state.
- Hardware address constants are not grouped by typed structures, so copy/paste mistakes in register names can compile while programming the wrong block.
- Some macros encode address alignment by shifting DMA addresses right by four; callers must pass suitably aligned DMA addresses.

## Test/Build Signals

- Build signal: compilation of the C3 ISP driver is the primary syntax and symbol-use check for this header.
- Register audit signal: `c3-isp-core.c`, `c3-isp-params.c`, `c3-isp-resizer.c`, and `c3-isp-stats.c` should compile without missing masks or helper macros.
- Runtime signal: successful streaming with correct frame dimensions, scaler behavior, stats DMA buffers, and parameter effects provides indirect validation of register offsets and fields.
- Debug signal: hardware register dumps compared against expected values after format/parameter changes are the best direct verification path.
