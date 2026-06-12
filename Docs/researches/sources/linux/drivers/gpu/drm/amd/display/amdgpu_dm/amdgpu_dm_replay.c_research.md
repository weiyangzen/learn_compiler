# Research: sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_replay.c

## Purpose
This file manages AMD DM Panel Replay capability and enable/disable flow for embedded DisplayPort links.

## Important APIs/Data Structures
Public APIs are `amdgpu_dm_link_supports_replay`, `amdgpu_dm_set_replay_caps`, `amdgpu_dm_link_setup_replay`, `amdgpu_dm_replay_enable`, `amdgpu_dm_replay_disable`, and `amdgpu_dm_replay_disable_all`. It uses `dc_link`, `amdgpu_dm_connector`, `dc_stream_state`, `replay_config`, DPCD `dpcd_caps`, adaptive sync caps, and `replay_debug_flags`.

## Control Flow
Support checking requires FreeSync capability, VSDB replay mode, eDP revision at least 1.3, AUX wake ALPM, adaptive sync SDP support, and nonzero replay line-deviation fields. Capability setup additionally requires embedded signal, no panel replay disallow flag, DMUB replay firmware capability, and initializes replay config with optional visual confirm. Link setup sets power option bits, enable-option bits, fast-resync policy based on min/max refresh, timing-sync policy, and marks replay enabled. Enable checks connector opt-out, calls link-service replay setup, sets coasting vtotal, and allows replay active. Disable clears replay allow-active per stream or globally.

## Dependencies
The file depends on DC link service callbacks, DMUB feature caps, AMD DM connector state, DPCD/adaptive sync data, and power helper headers.

## Integration Points
It integrates with link discovery, connector capability setup, stream enable/disable flows, and global display-manager power transitions. Runtime control is performed through `link->dc->link_srv`.

## Risks
Replay shares policy space with PSR and FreeSync; incorrect capability gating can enable replay on panels that cannot handle it. The connector `disallow_edp_enter_replay` flag can suppress enable even after capabilities were set. Fast-resync support derives from refresh-rate ratio and may be wrong if min/max vfreq are stale.

## Test/Build Signals
Runtime signals include replay support detection, visual-confirm debug behavior, successful DMUB feature-cap checks, replay allow-active transitions, coasting vtotal programming, and global disable across active streams.
