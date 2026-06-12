# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/hw/link_encoder.h

## Purpose
Defines link encoder interfaces for physical display output: legacy DIG/TMDS/LVDS/analog encoders, DPIA/USB-C paths, FEC, HPD, DP link training patterns, and HPO DP2 link encoders.

## Important APIs/Data Structures
`encoder_init_data` describes connector, HPD, engine, transmitter, and context inputs. `encoder_feature_support` records DP/HDMI capability bits and color/deep-color limits. `link_encoder` is the runtime object. `link_encoder_funcs` exposes setup, output enable/disable, DP lane and PHY pattern programming, MST allocation updates, HPD control, FEC, DPIA, muxing, and capability queries. `link_enc_assignment`, `link_enc_cfg_mode`, and DP2/HPO state structures support dynamic encoder assignment and DP2 link state.

## Control Flow
Consumers construct an encoder, call `hw_init` and `setup`, enable a protocol-specific output, then program DP lane settings/training patterns and optional MST/FEC/HPD state. HPO DP2 paths use a separate `hpo_dp_link_encoder_funcs` table.

## Dependencies
Uses graphics object, signal, DC type, link settings, MST allocation, and training-setting types supplied by other DC headers.

## Integration Points
Works with `link_enc_cfg.h` for dynamic DIG assignment, `link_hwss.h` for hardware sequencing, and stream encoders for end-to-end link enablement.

## Risks
The same object covers many protocols; selecting the wrong enable path or mux type can program an incompatible PHY. Assignment structures must stay synchronized with resource state during commits.

## Test/Build Signals
Build catches function signature mismatches. Runtime validation includes HPD detection, DP link training, MST payload updates, FEC status, and HDMI/DP output enablement.
