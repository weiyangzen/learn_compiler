# Research: sources/linux/drivers/gpu/drm/msm/dp/dp_reg.h

## Purpose

`dp_reg.h` is the MSM DP hardware register map and bit definition header. It provides offsets and field masks for DP TX core, HPD, AUX, mainlink, timing, SDP/audio, PSR, compression, interface, test-pattern, PHY AUX, and HDCP-related registers used by the DP submodules.

## Important APIs/Data Structures

- Core register offsets include `REG_DP_HW_VERSION`, `REG_DP_SW_RESET`, `REG_DP_PHY_CTRL`, clock, interrupt, mainlink, state, configuration, M/N, timing, MISC, lane mapping, and TU registers.
- HPD definitions include HPD control, interrupt status/ack/mask bits, state status masks, and event timers.
- AUX definitions cover control, data, transfer control, timeout, limits, status, interrupt transaction, and PHY AUX status registers.
- Stream/audio/SDP definitions include audio timing/config/status, generic SDP registers, VSC extension registers, `GEN0_SDP_EN`, `GENERIC0_SDPSIZE_VALID`, and `UPDATE_SDP`.
- Interface/TPG definitions include P0 timing registers, BIST enable, timing engine enable, TPG controls, wide-bus config, and DSC DTO.
- PSR and compression definitions include PSR config/cmd/status bits and compression mode control.

## Control Flow

This header has no executable flow. It enables control flow in other files by giving symbolic names to register offsets and bitfields. `dp_aux` uses AUX and HPD bits, `dp_ctrl` uses mainlink, PHY, training, PSR, and interrupt bits, `dp_panel.c` uses timing, SDP, TPG, wide-bus, and DSC DTO bits, and `dp_audio` uses audio packet and timestamp registers.

## Dependencies

The header depends only on Linux bitfield and bit helper macros. It is intentionally low-level and does not include DRM or platform device declarations.

## Integration Points

- `dp_display.c` depends on HPD interrupt masks through `msm_dp_aux_get_hpd_intr_status()`.
- `dp_panel.c` writes timing registers, interface config, SDP registers, and TPG registers from this header.
- `dp_utils.c` and `dp_panel.c` cooperate on generic SDP header packing and register writes.
- Controller and audio submodules use the same register namespace for link training, stream enable, audio packets, PSR, and snapshot block interpretation.

## Risks

- Offsets are relative to specific mapped DP subregions, so using a symbol with the wrong base can write the wrong hardware block.
- Some symbols have similar names with `REG_` and `MMSS_` prefixes, reflecting different address windows.
- Bitfield definitions encode hardware-version behavior; changing a value without matching hardware documentation can break link training, HPD, AUX, or stream output.
- HDCP and PHY AUX definitions are present even though this work item did not inspect the full users.

## Test/Build Signals

- Build checks mainly catch missing or renamed constants in DP submodules.
- Runtime signals are indirect: AUX transactions, HPD interrupts, link training, timing programming, audio, SDP emission, PSR, TPG, and snapshots all rely on these values.
- Hardware bring-up should verify register writes against expected offsets for both split-region and legacy single-region DT mappings.
