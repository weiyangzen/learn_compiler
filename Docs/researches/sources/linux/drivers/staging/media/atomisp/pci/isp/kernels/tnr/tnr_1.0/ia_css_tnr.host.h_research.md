# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/tnr/tnr_1.0/ia_css_tnr.host.h

## Purpose
Declares the host-side interface for TNR1 temporal noise reduction parameter encoding, ISP configuration, binary hookup, debug dumping, and DMEM state initialization.

## Important APIs/Data Structures
The exported symbols are `default_tnr_config`, `ia_css_tnr_encode()`, `ia_css_tnr_dump()`, `ia_css_tnr_debug_dtrace()`, `ia_css_tnr_config()`, `ia_css_tnr_configure()`, and `ia_css_init_tnr_state()`. It brings together `ia_css_binary`, `ia_css_tnr_state`, `ia_css_tnr_types`, and `ia_css_tnr_param` definitions.

## Control Flow
This header has no executable flow. Callers are expected to encode public `ia_css_tnr_config` values into ISP parameter memory, configure TNR frame DMA/state for a selected `ia_css_binary`, and initialize the circular temporal frame state before runtime use.

## Dependencies
Depends on CSS binary metadata, frame/state declarations, and TNR parameter layouts. The implementation is elsewhere.

## Integration Points
Integrated by ISP parameter configuration code and video/preview binaries that enable temporal noise reduction.

## Risks
API correctness depends on matching `NUM_VIDEO_TNR_FRAMES` and ISP parameter layout from the included headers. Null frame arrays or mismatched binary support would surface in implementation code.

## Test/Build Signals
Build coverage should catch missing included types and signature drift. Runtime validation should exercise TNR-enabled binaries and state reset paths.
