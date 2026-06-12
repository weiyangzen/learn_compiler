# Research: sources/linux/drivers/gpu/drm/i915/display/intel_vbt_defs.h

## Purpose

`intel_vbt_defs.h` defines packed C representations of Intel Video BIOS Table (VBT) and BIOS Data Block (BDB) records used by the i915 display driver. It is a schema header rather than executable logic: parsers can map binary firmware blocks into typed structures for panel, child device, backlight, eDP, MIPI, compression, mode, and feature metadata.

## Important APIs/Data Structures

- `struct vbt_header` and `struct bdb_header` describe the top-level VBT/BDB binary containers.
- `enum bdb_block_id` enumerates BDB block IDs, which is the central dispatch key for VBT parsing.
- Early display data structures include EDID PNP/product/DTD records, `bdb_general_features`, `bdb_general_definitions`, and `child_device_config`.
- Device constants define handle, type, port, wire, DVO, HDMI, DP AUX, and link-rate encodings.
- Panel-specific blocks include `bdb_edp`, `edp_power_seq`, `edp_fast_link_params`, `edp_full_link_params`, `bdb_lfp_options`, `bdb_lfp_data`, `bdb_lfp_backlight`, `bdb_lfp_power`, `bdb_chromaticity`, and `bdb_mipi_config`.
- DSC-related firmware data is represented by `dsc_compression_parameters_entry` and `bdb_compression_parameters`, with helpers such as `VBT_DSC_LINE_BUFFER_DEPTH()` and `VBT_DSC_MAX_BPP()`.

## Control Flow

There is no runtime control flow in this file. Control flow is implied by consumers that locate a BDB block by ID, validate the version/size, then cast the payload to the matching packed structure. Flexible array members and version comments indicate where consumers must branch by BDB version before reading fields.

## Dependencies

The file depends on fixed-width Linux integer types and bit helpers. It intentionally avoids driver object dependencies so it can act as a low-level binary contract for VBT parsing code. Many structures are marked `__packed`, making compiler layout behavior a direct dependency.

## Integration Points

VBT parsing code uses these definitions to populate i915 connector, panel, backlight, eDP, DSI/MIPI, DP, HDMI, PSR, power sequencing, and DSC capability state. The compression block integrates with DSC setup by supplying firmware slice counts, line-buffer depth, block prediction support, BPC support, maximum BPP, and slice height.

## Risks

Packed firmware schemas are fragile: a field read against the wrong BDB version can silently reinterpret later bytes. Several arrays are sized for 16 panels/configurations, while some blocks use variable-length arrays, so every consumer must bounds-check block length before indexing. Bitfields depend on compiler layout assumptions already embedded in the kernel. Legacy and new encodings for the same concept, such as child device handles and DP link rates, must not be mixed.

## Test/Build Signals

Build coverage mainly catches syntax, type, and duplicate-definition failures. Runtime confidence comes from booting systems with varied VBT versions and checking parser logs for sane child devices, panel power sequencing, backlight ranges, DP/eDP link limits, MIPI parameters, and DSC compression parameters. Firmware fuzzing or length-truncated VBT tests are useful because most risk is malformed or version-mismatched binary data.
