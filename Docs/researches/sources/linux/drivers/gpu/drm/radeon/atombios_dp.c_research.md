# Research: sources/linux/drivers/gpu/drm/radeon/atombios_dp.c

## Purpose

This file implements DisplayPort support for AtomBIOS-based Radeon display paths. It provides AUX channel transport, DPCD probing, DP link-rate and lane selection, sink power control, panel-mode selection, link validation, and the two-stage DisplayPort link training sequence.

## Important APIs/Data Structures

- `radeon_atom_copy_swap()` copies AUX/I2C payloads to and from AtomBIOS scratch space, with big-endian word swapping when needed.
- `radeon_dp_aux_init()` wires a connector's `drm_dp_aux` object to either native DCE5 AUX transfer or AtomBIOS AUX transfer, then marks the DDC bus as AUX-capable.
- `radeon_dp_getdpcd()` reads receiver capabilities into `struct radeon_connector_atom_dig::dpcd` and probes optional sink/branch OUI values.
- `radeon_dp_set_link_config()` computes and stores `dp_lane_count` and `dp_clock` for a connector based on mode clock, DPCD capability, bpc, and bridge quirks.
- `radeon_dp_mode_valid_helper()` checks whether a mode can fit over the current DP link capabilities, including DP 1.2 restrictions for high link rates.
- `struct radeon_dp_link_train_info` collects all transient link-training state: device, encoder, connector, selected link clock, lane count, DPCD, train-set bytes, link status, AUX pointer, and DPEncoderService routing flags.

## Control Flow

- Atom AUX transfers enter `radeon_dp_aux_transfer_atom()`. It builds the DP AUX header, applies AtomBIOS payload size limits, delegates to `radeon_process_aux_ch()`, maps AtomBIOS reply status into Linux errors, and stores `msg->reply`.
- DPCD probing reads `DP_DPCD_REV` through `drm_dp_dpcd_read()`. A full read populates connector-private DPCD state; failed reads clear DPCD revision to zero.
- Link configuration uses `radeon_dp_get_dp_link_config()`. It converts monitor bpc to bpp, iterates possible lane counts and link rates, and chooses the first combination with enough bandwidth. Nutmeg bridge handling forces a 2.7 GHz rate search.
- Panel-mode selection in `radeon_dp_get_panel_mode()` checks DCE generation, DP bridge type, eDP connector type, and `DP_EDP_CONFIGURATION_CAP` to select external DP, internal DP1, or internal DP2 panel mode.
- Link training starts at `radeon_dp_link_train()`. It skips non-DP sinks, decides whether `DPEncoderService` can safely program training patterns, fills `radeon_dp_link_train_info`, then runs init, clock recovery, channel equalization, and finish steps.
- Clock recovery programs training pattern 1, repeatedly reads link status, checks `drm_dp_clock_recovery_ok()`, applies sink-requested voltage/pre-emphasis changes, and fails on max voltage or repeated unchanged voltage.
- Channel equalization selects TPS3 when supported, otherwise TPS2, then loops on `drm_dp_channel_eq_ok()` while updating voltage/pre-emphasis from sink adjust requests.

## Dependencies

- DRM DP helper APIs from `drm/display/drm_dp_helper.h`, including DPCD reads/writes, link-status parsing, lane/link-rate helpers, and training delays.
- Radeon connector, encoder, and I2C/AUX channel state from `radeon.h`.
- AtomBIOS command execution from `atom.h` and `atom-bits.h`, especially `ProcessAuxChannelTransaction` and `DPEncoderService`.
- Encoder control helpers implemented in `atombios_encoders.c`, notably `atombios_dig_encoder_setup()` and `atombios_dig_transmitter_setup()`.
- Runtime hardware-generation decisions through macros such as `ASIC_IS_DCE4()` and `ASIC_IS_DCE5()`.

## Integration Points

- Connector detection and mode validation rely on `radeon_dp_getdpcd()`, `radeon_dp_getsinktype()`, and `radeon_dp_mode_valid_helper()` to populate and use DP sink capability data.
- Encoder mode setup consumes `dp_clock`, `dp_lane_count`, and `panel_mode` stored by this file in connector and encoder private structures.
- CRTC PLL setup in `atombios_crtc.c` uses the connector DP clock when adjusting and selecting PLLs.
- Encoder DPMS in `atombios_encoders.c` powers DP/eDP sinks, invokes link training, and turns DP video on after successful training steps.
- The Linux I2C/DDC path shares the Radeon I2C channel object with DP AUX, so channel mutexing and AtomBIOS scratch locking protect both command paths.

## Risks

- AUX payload sizing is constrained by AtomBIOS tables, not only hardware. Writes over 12 bytes and messages over 16 bytes are rejected.
- `radeon_process_aux_ch()` uses shared AtomBIOS scratch memory and two mutexes; lock ordering must remain consistent with I2C and other AtomBIOS users.
- Link-rate selection is bandwidth-based and hardware-generation-sensitive. Incorrect bpc, DP 1.2 capability, bridge ID, or DPCD data can reject valid modes or accept modes that fail training.
- Training pattern programming has a firmware-version workaround: DPEncoderService command revisions above 1.1 are avoided for training-pattern selection. Removing that condition may break affected firmware.
- Link training currently logs failures and still runs finish cleanup, but the public `radeon_dp_link_train()` return type is `void`, so callers do not receive a direct success/failure status.

## Test/Build Signals

- Build signal: the file must compile against current DRM DP helper names, AtomBIOS parameter structs, and Radeon connector private fields.
- AUX signal: DPCD reads should return the expected receiver capability block, and `DPCD: ...` debug output confirms that AUX transfer, scratch copying, and reply parsing work.
- Mode-validation signal: high-clock modes should be rejected with `MODE_CLOCK_HIGH` when link capabilities or DP 1.2 support are insufficient.
- Link-training signal: debug output reports requested and selected voltage/pre-emphasis values; errors such as `clock recovery failed`, `channel eq failed`, or link-status read failures identify DP training problems.
- Power signal: eDP/DP sinks should transition cleanly through D0/D3 using `radeon_dp_set_rx_power_state()` without breaking subsequent AUX transactions.
