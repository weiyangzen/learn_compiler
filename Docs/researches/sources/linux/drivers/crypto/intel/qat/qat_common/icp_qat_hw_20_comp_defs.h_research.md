# Research: sources/linux/drivers/crypto/intel/qat/qat_common/icp_qat_hw_20_comp_defs.h

## Purpose
Defines the detailed bit positions, masks, enums, and default values for QAT 2.0 compression and decompression configuration CSRs.

## Important APIs/data structures
Contains many enum families such as `icp_qat_hw_comp_20_scb_control`, `...rmb_control`, `...som_control`, `...lbms`, `...search_depth`, `...hw_comp_format`, `...min_match_control`, and decompression counterparts like `icp_qat_hw_decomp_20_speculative_decoder_control`. Each field also has explicit bit position, mask, and default-value macros.

## Control flow
No executable logic exists here. The definitions are consumed by the builders in `icp_qat_hw_20_comp.h`, which translate typed choices into bit-packed CSR words.

## Dependencies
This file is self-contained apart from standard preprocessing.

## Integration points
Directly paired with `icp_qat_hw_20_comp.h`. Indirectly influences compression request setup by defining which hardware tuning knobs software can express for 2.0 devices.

## Risks
The file is long and field-dense, so maintenance errors are easy to make. Default values encode policy as well as hardware capability; changing them affects compression ratio, latency, and supported formats even if the build still succeeds.

## Test/build signals
Build signals are macro and enum consistency with the builder header. Runtime confirmation depends on compression hardware operating correctly for the selected format, history-buffer size, and search-depth settings.
