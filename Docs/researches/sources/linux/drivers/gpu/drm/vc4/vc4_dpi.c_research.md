# Research: sources/linux/drivers/gpu/drm/vc4/vc4_dpi.c

## Purpose

`vc4_dpi.c` implements the VC4 MIPI DPI/Nokia ViSSI output block as a DRM encoder component. It configures DPI output format, channel ordering, signal polarity, pixel clocking, bridge/panel attachment, and debugfs register exposure for the BCM2835 DPI hardware.

## Important APIs and Data Structures

- `struct vc4_dpi` wraps `struct vc4_encoder`, the platform device, mapped DPI registers, pixel/core clocks, and debugfs regset.
- DPI register field constants describe `DPI_C` output enable, RGB order, output format, polarity, signal disable, and enable bits, plus the expected `DPI_ID_VALUE`.
- `vc4_dpi_encoder_helper_funcs` supplies `.enable`, `.disable`, and `.mode_valid`.
- `vc4_dpi_encoder_funcs` supplies `.late_register` for debugfs.
- `vc4_dpi_driver` is the platform driver exported through `vc4_drv.h`.

## Control Flow

Probe only adds the component. Bind performs the DRM-visible setup: allocate `vc4_dpi`, mark the encoder type as `VC4_ENCODER_TYPE_DPI`, map registers, initialize the regset, validate the hardware ID register, acquire `core` and `pixel` clocks, enable the core clock with a managed cleanup action, initialize the DRM encoder, attach helper callbacks, attach a downstream bridge or panel from device tree, and store driver data.

Encoder enable locates the connector currently using this encoder to inspect `display_info.bus_formats` and `bus_flags`. It builds a `DPI_C` register value from the connector bus format, RGB/BGR ordering, sync mode, sync polarities, data-enable polarity, and the mode flags. It then writes `DPI_C`, sets the pixel clock to the mode clock in Hz, and prepares/enables the pixel clock. Disable only disables/unprepares the pixel clock. Mode validation rejects interlaced modes and otherwise accepts the mode.

## Dependencies

The file depends on DRM encoder/bridge/panel helpers, OF bridge lookup, media bus format definitions, Linux clock APIs, component APIs, VC4 shared types, and VC4 register helper macros. It uses `vc4_ioremap_regs()` from `vc4_drv.c` and `vc4_debugfs_add_regset32()` from debugfs support.

## Integration Points

- `vc4_drv.c` registers `vc4_dpi_driver` as one component in the master VC4 device.
- CRTC setup uses `VC4_ENCODER_TYPE_DPI` and encoder `possible_crtcs` assignment from `vc4_crtc.c` to select the PixelValve path that can feed DPI.
- The downstream display chain is represented by a DRM bridge from device tree; no connector is created directly in this file.
- Debugfs exposes `dpi_regs` during encoder late registration.

## Risks

Bus-format selection currently assumes the first connector bus format applies uniformly across the bridge chain. Unknown bus formats log an error but continue with the current `DPI_C` value. Clock enable failure after register programming is only logged, not unwound inside enable. Interlaced modes are rejected; callers expecting DPI interlace support will fail mode validation.

## Test and Build Signals

Build signals are successful platform-driver compilation with DRM bridge/panel and media bus format APIs. Runtime signals include correct `DPI_ID` probing, successful core and pixel clock acquisition, bridge attachment from device tree, visible `dpi_regs` debugfs output, accepted non-interlaced modes, and panel output with expected color ordering and sync polarity.
