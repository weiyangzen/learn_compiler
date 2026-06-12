# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/binary/src/binary.c

## Purpose
Implements firmware binary metadata loading, binary matching, resolved frame/grid/table computation, and shading/DVS/3A metadata reporting.

## Important APIs/Data Structures
Maintains `all_binaries` and per-mode `binary_infos`. Implements `ia_css_binary_init_infos()`, `ia_css_binary_uninit()`, `ia_css_binary_fill_info()`, `ia_css_binary_find()`, shading/grid info APIs, `ia_css_binary_max_vf_width()`, parameter cleanup, and binary list retrieval.

## Control Flow
Initialization loads ISP blobs into XMEM and links them by mode. `ia_css_binary_find()` iterates candidates and filters by continuous/striped support, pipe version, feature flags, DVS/DS/DZ/XNR/DPC support, input/output bounds, formats, VF requirements, BDS factor, and BLI constraints, then calls `ia_css_binary_fill_info()`. Fill allocates ISP parameters, computes internal/input/output/VF frame info, table sizes, DIS info, and left padding.

## Dependencies
Uses firmware blob metadata, HMM allocation, ISP parameter allocation, frame utilities, VF configuration, shading/BDS helpers, SDIS setup, AtomISP logging, and CSS debug macros.

## Integration Points
Used by pipe construction to choose and instantiate firmware binaries for preview, video, capture, VF, and copy paths.

## Risks
Matching is sensitive to descriptor completeness; `req_bin_out_info` and input info are required in many paths. Error unwinding destroys parameters after VF config failure. The source shows duplicated tokens around `binary_init_pc_histogram` and an `else` duplication in output bit-depth handling, so build status is an important signal.

## Test/Build Signals
A full AtomISP build is essential. Runtime should test each binary mode, no-match diagnostics, VF configuration, DVS/shading grid calculations, and init/uninit memory cleanup.
