# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hpo/dcn42/dcn42_hpo_dp_link_encoder.c

## Purpose
Provides the DCN4.2 HPO DP link encoder variant. It reuses DCN3.1/DCN3.2 operations but overrides state readback to match the DCN4.2 available virtual-channel register set.

## Important APIs and Data Structures
- `dcn42_hpo_dp_link_enc_read_state()` reads link status, lane count, mode, VC0-VC2 stream allocation, and VC0-VC2 rate controls.
- `dcn42_hpo_dp_link_encoder_funcs` reuses DCN3.1 operations and DCN3.2 alt-mode detection while substituting DCN4.2 read state.
- `hpo_dp_link_encoder42_construct()` initializes the object and installs the DCN4.2 function table.

## Control Flow
Readback downcasts to the DCN3.1 layout, asserts the state pointer, reads common link fields, then reads only three stream allocation and VCP rate rows. Construction initializes context, instance, unknown HPD/transmitter defaults, and register metadata.

## Dependencies
The file includes DC BIOS types, DCN3.1 and DCN3.2 link encoder headers, the DCN4.2 header, register helpers, and `stream_encoder.h`.

## Integration Points
DCN4.2 resource code uses this constructor to share HPO link behavior while tailoring debug/state collection. Link training, MST allocation, FFE, and PHY control still enter through shared callbacks.

## Risks
`update_stream_allocation_table()` still comes from DCN3.1 and programs up to four VC rows, while DCN4.2 readback only reports three rows; this mismatch should reflect hardware capability or be handled by callers. The header end comment names DCN32, suggesting copy-forward maintenance risk.

## Test and Build Signals
Build coverage requires DCN4.2 register tables to match shared DCN3.1 structures. Runtime signals include successful DCN4.2 HPO link bring-up and debug state dumps that do not read nonexistent VC3 fields.
