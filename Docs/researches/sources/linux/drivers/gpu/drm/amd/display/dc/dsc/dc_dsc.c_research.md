# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dsc/dc_dsc.c

## Purpose
This file is the display-core policy and capability layer for Display Stream Compression. It parses DP DSC DPCD capability bytes, merges sink and AMD encoder limits, chooses slice counts and target bits-per-pixel, and exposes helpers for compressed and uncompressed bandwidth calculations.

## Important APIs/Data Structures
Public entry points include `dc_dsc_parse_dsc_dpcd`, `dc_dsc_compute_bandwidth_range`, `dc_dsc_compute_config`, `dc_bandwidth_in_kbps_from_timing`, `dc_dsc_stream_bandwidth_in_kbps`, `dc_dsc_stream_bandwidth_overhead_in_kbps`, policy setters, and `dc_dsc_get_default_config_option`. The central structures are `dsc_dec_dpcd_caps`, `dsc_enc_caps`, `dc_dsc_config`, `dc_dsc_policy`, `dc_dsc_bw_range`, and `dc_crtc_timing`.

## Control Flow
DPCD parsing converts encoded sink fields into normalized decoder caps. Configuration starts by fetching encoder caps through `display_stream_compressor->funcs`, deriving ODM-related minimum slices, intersecting sink/encoder caps, validating pixel format, color depth, throughput, branch limits, slice width, and slice height, then optionally choosing target bpp against a requested link bandwidth. Bandwidth range computation reuses the same setup path and then fills native, min-DSC, and max-DSC kbps values.

## Dependencies
The file depends on DRM DP/DSC helpers, fixed-point math, `clk_mgr` for DISPCLK/DSCCLK, resource caps for DSC engine count, and DSC backend callbacks in `struct dsc_funcs`.

## Integration Points
It feeds stream/resource validation and link training decisions with DSC feasibility and bandwidth numbers. Hardware backends consume the resulting `dc_dsc_config` through `dsc_set_config`; link code supplies DPCD blocks and link encoding format.

## Risks
Global policy flags affect all calls. Incorrect DPCD decoding, bpp increment handling, or slice divisibility decisions can silently reject valid modes or program unusable DSC. 128b/132b and DSC stream overhead math is sensitive to fixed-point rounding and debug override flags.

## Test/Build Signals
Build coverage requires DRM AMD DC and these DSC files in the display object list. Useful tests are DPCD parsing with malformed caps, RGB/YCbCr 4:4:4/4:2:2/4:2:0 mode selection, eDP max bpp limits, forced ODM overrides, and bandwidth comparisons across DP 8b/10b, DP 128b/132b, and HDMI FRL.
