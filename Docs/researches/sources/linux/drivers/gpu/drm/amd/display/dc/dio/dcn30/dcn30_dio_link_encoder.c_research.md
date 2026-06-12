# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn30/dcn30_dio_link_encoder.c

## Purpose
Implements the DCN3.0 DIO link encoder object. It binds a DCN3-specific link encoder function table to mostly inherited DCN1/DCN2 behavior, initializes AUX/TMDS hardware, maps UNIPHY transmitters to preferred DIG engines, and imports encoder capability flags from VBIOS.

## Important APIs/Data Structures
- `dcn30_link_encoder_validate_output_with_stream()` delegates validation to `dcn10_link_encoder_validate_output_with_stream()`.
- `dcn30_link_enc_funcs` is the central dispatch table for `struct link_encoder_funcs`.
- `dcn30_link_encoder_construct()` fills `struct dcn10_link_encoder` fields inside a `struct dcn20_link_encoder`.
- `enc3_hw_init()` programs AUX DPHY RX/TX control constants, sets legacy `TMDS_CTL0`, and calls `dcn10_aux_initialize()`.
- `bp_encoder_cap_info` carries VBIOS capability bits for HBR2, HBR3, HDMI 6Gbps, DP2, UHBR rates, and USB-C DP.

## Control Flow
Construction assigns function pointers, context, object IDs, HPD/connector state, feature flags, output signal mask, register tables, and preferred DIG engine based on `init_data->transmitter`. It then defaults HDMI 6Gbps on, queries VBIOS with `get_encoder_cap_info()`, overlays capability flags when successful, logs a warning on failure, and applies the `hdmi20_disable` debug override. Hardware init performs fixed AUX register writes before initializing AUX services.

## Dependencies
This file depends on register helper macros, `core_types.h`, `link_encoder.h`, `stream_encoder.h`, `dc_bios_types.h`, `gpio_service_interface.h`, and inherited link encoder helpers from earlier DCN generations.

## Integration Points
The constructor is called by DC resource creation for DCN3.0 link encoders. The function table integrates with the display core's generic link encoder interface for DP, MST, TMDS, FEC, HPD, PSR, DIG routing, and link capability queries.

## Risks
The constructor assumes valid VBIOS function pointers and correct transmitter enumeration. A bad transmitter falls into `ASSERT_CRITICAL()` and leaves `ENGINE_ID_UNKNOWN`. Fixed AUX programming values and capability overlays are hardware-sensitive; wrong values can break AUX transactions, DP training, or advertised link rates.

## Test/Build Signals
Build signals include unresolved inherited helper names or mismatched function table signatures. Runtime validation requires successful DP AUX initialization, HPD handling, DP/MST/HDMI output bring-up, FEC status, and VBIOS capability reporting.
