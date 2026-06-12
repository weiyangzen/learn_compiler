# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_clockpowergating.c

## Purpose
`smu7_clockpowergating.c` implements SMU7 clock-gating and power-gating helpers for UVD, VCE, GFX, and selected system/GFX clock-gating blocks.

## Important APIs/data structures
- `smu7_powergate_uvd()` and `smu7_powergate_vce()` gate or ungate multimedia blocks, update IP power/clock-gating state, and send SMC power/DPM messages.
- `smu7_disable_clock_power_gating()` ungates UVD and VCE and updates backend state flags.
- `smu7_update_clock_gatings()` translates packed PP group/block/state IDs into SMC clock-gating feature masks.
- `smu7_powergate_gfx()` enables or disables static per-CU GFX power gating through SMC messages.

## Control flow
UVD and VCE gating follow a symmetric sequence: update backend `uvd_power_gated` or `vce_power_gated`, gate IP and clock states, disable DPM, then power down; ungating powers up, ungates clock and power states, then enables DPM and refreshes SMC tables. Clock-gating updates decode the message ID by group and block, choose enable/disable messages for CG and LS bits, and pass feature masks to the SMC.

## Dependencies
The file depends on `smu7_hwmgr` backend fields, SMC message helpers `smum_send_msg_to_smc*()`, SMC table update helpers, platform/feature checks such as `phm_cf_want_uvd_power_gating()`, and amdgpu IP power/clock-gating APIs.

## Integration points
SMU7 hardware managers expose these helpers through their power-gating and clock-gating callbacks. The functions integrate the PowerPlay policy layer, amdgpu IP block state, and SMU firmware feature control.

## Risks
Most helper calls ignore intermediate return values, so partial gating failures can leave backend flags and actual hardware state inconsistent. `smu7_update_clock_gatings()` returns `-EINVAL` for unsupported group/block encodings, making bitfield encoding correctness important. Gating sequence order is hardware-sensitive and can affect video engines.

## Test/build signals
Runtime tests should exercise UVD/VCE gate and ungate sequences with power-gating policy enabled and disabled, verify backend state flags, and check SMC message failures. Clock-gating tests should cover all supported PP blocks plus invalid encodings. Build signals include missing SMC feature masks or PP bitfield constants.
