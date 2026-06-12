# Research: sources/linux/drivers/media/platform/allegro-dvt/nal-hevc.c

## Purpose
This file converts between selected HEVC/H.265 NAL units and C structures. It supports VPS, SPS, PPS, and filler data generation/parsing for encoder drivers that need to supply parameter sets outside hardware output.

## Important APIs/Data Structures
Exported APIs are `nal_hevc_write_vps()`, `nal_hevc_read_vps()`, `nal_hevc_write_sps()`, `nal_hevc_read_sps()`, `nal_hevc_write_pps()`, `nal_hevc_read_pps()`, `nal_hevc_write_filler()`, and `nal_hevc_read_filler()`. Internal syntax walkers include profile-tier-level, VPS, HRD, VUI, SPS, and PPS RBSP functions. NAL unit types covered are `VPS_NUT`, `SPS_NUT`, `PPS_NUT`, and `FD_NUT`.

## Control Flow
Public writers initialize an RBSP writer, output a start code and two-byte HEVC NAL header, walk the selected syntax structure, add trailing bits, and return the byte count. Readers validate the start code and expected NAL unit type for VPS/SPS/filler, then parse into caller-provided structures. Unsupported syntax branches set the RBSP error state.

## Dependencies
The implementation depends on kernel helpers, V4L2 controls, `nal-hevc.h`, and `nal-rbsp.h`. It exports symbols for the Allegro core and any other linked users.

## Integration Points
`allegro-core.c` calls the writer functions to prepend HEVC VPS/SPS/PPS around IDR/I frames and to pad unused non-VCL space. Firmware encode responses provide tile row/column dimensions that are incorporated into PPS generation.

## Risks
The implementation supports a constrained HEVC subset and rejects scaling lists, multilayer/3D/SCC/range extensions, long-term references, short-term reference picture sets, and timing-info VPS extensions. Parser loops depend on fixed array capacities and constrained sub-layer handling. In `nal_hevc_rbsp_hrd_parameters()`, the NAL HRD branch calls the VCL HRD array, which should be treated carefully if NAL HRD parsing is expanded.

## Test/Build Signals
Compilation under `CONFIG_VIDEO_ALLEGRO_DVT` verifies exported symbol use. Runtime signals include no negative returns from VPS/SPS/PPS/filler generation during HEVC frame completion and valid bitstreams accepted by HEVC decoders for the limited profile/tier/level combinations supported by the driver.
