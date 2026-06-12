# Research: sources/linux/drivers/gpu/drm/meson/meson_vpp.c

## Purpose
`meson_vpp.c` initializes Meson Video Post Processing state and provides the encoder mux helper. It programs dummy data, FIFO sizes, blend defaults, scaler disables, scaler filter coefficients, and basic video adjustment defaults so the VIU output can be routed through VPP to the selected encoder.

## Important APIs/Data Structures
- Public functions in this file: `meson_vpp_setup_mux()` and `meson_vpp_init()`.
- Static filter tables: `vpp_filter_coefs_4point_bspline` for OSD scaling and `vpp_filter_coefs_bicubic` for video scaling.
- Internal helpers write 33 coefficient entries to OSD or VD scaler coefficient ports, selecting horizontal or vertical coefficient banks.

## Control Flow
`meson_vpp_setup_mux()` writes the requested mux selector directly to `VPU_VIU_VENC_MUX_CTRL`. `meson_vpp_init()` applies SoC-specific dummy-data and Dolby-path setup, initializes output FIFO and hold-line registers, disables legacy preblend/postblend and plane paths for non-G12A devices, disables OSD scalers, enables video scaler output defaults, enables minus black level on VADJ1, and loads OSD and VD filter coefficients for both axes.

## Dependencies
The file depends on `meson_drv.h` for private state and compatibility checks, `meson_registers.h` for register fields, and `meson_vpp.h` for public mux definitions. It uses MMIO write helpers and SoC compatibility constants such as GXL, GXM, and G12A.

## Integration Points
VENC mode setup calls `meson_vpp_setup_mux()` to route VIU/VPP output to ENCL, ENCI, or ENCP. Driver initialization calls `meson_vpp_init()` before active modesetting so that blend/scaler/FIFO state is predictable.

## Risks
- Initialization is SoC-specific and contains hardware-tuned constants; wrong compatibility detection can produce blank or color-shifted output.
- Non-G12A blend disabling assumes the driver only uses OSD1 postblend.
- Header-declared interlace scaler helpers are not implemented in this file, so the implementation contract is split or incomplete within the listed files.
- Coefficient-table length is implicit in the hardcoded 33-iteration loops.

## Test/Build Signals
Compile signals include all VPP register macros resolving and references to `meson_vpp_setup_mux()` linking. Runtime signals include valid black dummy background, stable OSD1 scanout through ENCI/ENCP/ENCL routes, and no scaler coefficient programming faults during init.
