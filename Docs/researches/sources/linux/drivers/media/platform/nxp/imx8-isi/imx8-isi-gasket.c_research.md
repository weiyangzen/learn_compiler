# Research: sources/linux/drivers/media/platform/nxp/imx8-isi/imx8-isi-gasket.c

## Purpose

`imx8-isi-gasket.c` implements SoC-specific gasket programming callbacks for the i.MX8MN/i.MX8MP-style gasket and the i.MX93 camera mux/gasket. The crossbar calls these operations when enabling or disabling upstream streams so CSI/parallel data reaches the ISI with the right data type and source mode.

## Important APIs/Data Structures

- `mxc_imx8_gasket_ops` exports enable/disable callbacks for i.MX8MN/i.MX8MP-style per-port gasket registers.
- `mxc_imx93_gasket_ops` exports enable/disable callbacks for the i.MX93 display-mix camera mux register.
- i.MX8 macros define `GASKET_BASE(port)`, `GASKET_CTRL`, `GASKET_HSIZE`, `GASKET_VSIZE`, data-type field, dual-component enable, and enable bit.
- i.MX93 macros define `DISP_MIX_CAMERA_MUX`, data-type field, gasket enable, and source-type bit.

## Control Flow

For i.MX8-style platforms, enable writes the active width and height to the selected port's gasket registers, encodes the CSI-2 data type from the frame descriptor, enables dual-component mode for YUV422 8-bit data, sets enable, and writes the control register. Disable clears the control register for that port.

For i.MX93, enable encodes the frame descriptor data type, sets gasket enable, selects parallel-camera source type when the frame descriptor type is parallel, and writes the camera mux register. Disable clears the mux register.

## Dependencies

- Linux bitfield, bits, and regmap helpers.
- MIPI CSI-2 data type definitions from `<media/mipi-csi2.h>`.
- V4L2 media-bus frame descriptor and frame format data supplied through `imx8-isi-core.h`.
- A valid `isi->gasket` regmap obtained by core probe from the `fsl,blk-ctrl` phandle.

## Integration Points

- `mxc_imx8_gasket_ops` is referenced by platform data for i.MX8MN, i.MX8MP, and similar gasket-backed SoCs.
- `mxc_imx93_gasket_ops` is referenced by i.MX93 platform data.
- `imx8-isi-crossbar.c` invokes these operations on first stream enable and final stream disable for a crossbar input.
- Core probe only looks up the gasket syscon when platform data provides `gasket_ops`.

## Risks

- i.MX8 YUV422 dual-component mode is enabled unconditionally for `MIPI_CSI2_DT_YUV422_8B`; this assumes upstream CSIS configuration matches that mode.
- i.MX93 uses a single `DISP_MIX_CAMERA_MUX` register and ignores the `port` argument; this matches current one-port data but would need revision for multi-port variants.
- The enable callbacks trust the crossbar to validate frame descriptor entry count and format availability.
- Regmap write errors are ignored because the callback signatures return `void`.

## Test/Build Signals

- Build validates exported `mxc_gasket_ops` symbols against the shared header.
- Runtime tests should verify gasket writes when streams start, control register clearing on stream stop, CSI-2 YUV422 capture, parallel source selection on i.MX93, and probe failure when `fsl,blk-ctrl` is missing on gasket-backed platform data.
