# Research: sources/linux/drivers/gpu/drm/imx/dcss/dcss-ss.c

## Purpose
`dcss-ss.c` manages the DCSS subsampler/synchronizer block. It programs display timing, HSYNC/VSYNC/data-enable positions and polarity, fixed subsampling coefficients, chroma clipping, and block run/stop state.

## Important APIs/Data Structures
The private `struct dcss_ss` stores device, MMIO base, context-loader handle, context id, and `in_use` state. Public functions are `dcss_ss_init()`, `dcss_ss_exit()`, `dcss_ss_subsam_set()`, `dcss_ss_sync_set()`, `dcss_ss_enable()`, and `dcss_ss_shutoff()`. `dcss_ss_write()` mirrors the DTG pattern: direct writes before use and context-loader writes always.

## Control Flow
Initialization allocates the SS object, maps one 4K register page, and selects `CTX_SB_HP`. `dcss_ss_subsam_set()` writes fixed coefficient/mode/clip values for the subsampling path. `dcss_ss_sync_set()` converts `videomode` timing into total display size, HSYNC/VSYNC start and end positions, data-enable upper-left/lower-right coordinates, and polarity bits. Enable writes `RUN_EN` and marks the block in use; shutoff writes zero directly and clears `in_use`. Exit also writes zero to stop the block.

## Dependencies
The file depends on `dcss-dev.h` for `struct dcss_dev`, `struct dcss_ctxld`, `dcss_writel()`, and `dcss_ctxld_write()`. It uses `struct videomode` fields supplied by the CRTC mode-setting path.

## Integration Points
The CRTC/modeset path is expected to call `dcss_ss_sync_set()` with the active video mode and sync polarities, then `dcss_ss_enable()` as part of display pipeline activation. The context loader ensures SS register changes align with the rest of the DCSS pipeline. The SS output timing must match DTG timing and downstream bridge expectations.

## Risks
The timing math differs slightly from DTG for `de_ulc_y`, so changing one block without the other can create active-area mismatch. Fixed values in `dcss_ss_subsam_set()` are hardware-specific and undocumented locally. `dcss_ss_write()` writes directly only when not in use, making context-loader behavior essential after enable.

## Test/Build Signals
Build coverage requires DCSS context-loader symbols and `videomode` definitions. Runtime signals include correct sync polarity on external displays, no active-area shift relative to DTG, successful start/stop through `RUN_EN`, and stable behavior when modes change after the block is already active.
