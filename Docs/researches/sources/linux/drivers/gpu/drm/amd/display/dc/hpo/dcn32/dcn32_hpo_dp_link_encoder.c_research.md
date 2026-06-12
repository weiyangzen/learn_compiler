# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hpo/dcn32/dcn32_hpo_dp_link_encoder.c

## Purpose
Provides the DCN3.2 HPO DP link encoder variant by reusing DCN3.1 link operations and installing a DCN3.2-specific function table and alt-mode callback.

## Important APIs and Data Structures
- `dcn32_hpo_dp_link_enc_is_in_alt_mode()` reads `RDPCS_PHY_DPALT_DISABLE`.
- `dcn32_hpo_dp_link_encoder_funcs` points most operations to DCN3.1 implementations.
- `hpo_dp_link_encoder32_construct()` initializes the base object with DCN3.2 functions and register metadata.

## Control Flow
Alt-mode detection downcasts to the DCN3.1 object layout, asserts transmitter range, reads the transmitter-indexed RDPCSTX control register, and returns true when alt mode is not disabled. Construction mirrors DCN3.1 but installs the DCN3.2 function table.

## Dependencies
The file includes DC BIOS types, the DCN3.1 link encoder header, its DCN3.2 header, register helpers, and `stream_encoder.h`. It relies on the DCN3.1 structure layout and shared functions.

## Integration Points
DCN3.2 resource code can construct link encoders using this variant while sharing DCN3.1 behavior for PHY enable, link enable, test pattern, MST allocation, VCP throttling, state readback, and FFE.

## Risks
Because it reuses `struct dcn31_hpo_dp_link_encoder`, DCN3.2-specific register layout changes must remain compatible with the shared structure. The duplicate alt-mode declaration in the header is harmless but untidy. Unsupported transmitter indices assert.

## Test and Build Signals
Build proves DCN3.2 mask lists and DCN3.1 shared symbols resolve. Runtime signals are successful DCN3.2 HPO DP output and correct alt-mode status for USB-C/DP Alt Mode paths.
