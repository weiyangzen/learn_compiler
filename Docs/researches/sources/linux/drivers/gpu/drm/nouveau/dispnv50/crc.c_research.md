# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/crc.c

## Purpose
This file implements debugfs DRM CRC capture orchestration for NV50 display heads. It parses source names, allocates and flips notifier contexts, integrates CRC enable/disable into atomic commits, reports CRC entries on vblank, and exposes a debugfs flip-threshold control.

## Important APIs/Data Structures
- `nv50_crc_sources[]` maps source enums to DRM source strings.
- `struct nv50_crc` state in each head tracks two notifier contexts, vblank work, source, frame counter, entry index, flip threshold, and context flip flags.
- Public DRM hooks include `nv50_crc_verify_source()`, `nv50_crc_get_sources()`, and `nv50_crc_set_source()`.
- Atomic helpers include check, start, stop, init/release context, set, and clear routines.
- `nv50_crc_handle_vblank()` drains notifier entries and schedules context flips.

## Control Flow
Setting a non-none source allocates two notifier contexts, updates the head atomic state, and commits. Atomic commit later programs hardware through generation-specific `nv50_crc_func` callbacks and starts vblank reporting. Vblank handling reads entries until an empty slot or buffer end, flips notifier contexts near the configured threshold using `drm_vblank_work`, and accounts for the known lost frame during context switches. Disabling CRC clears reporting, waits for contexts to finish, and frees contexts.

## Dependencies
The file depends on debugfs, DRM atomic/vblank/CRC APIs, NVIF memory/object APIs, nouveau DRM/core/head/window/handle headers, and generation-specific callbacks from `struct nv50_crc_func`.

## Integration Points
Core function tables provide the CRC backend. Head registration calls `nv50_head_crc_late_register()`, vblank paths call `nv50_crc_handle_vblank()`, and atomic commit paths call the CRC atomic helpers. User space interacts via DRM CRC source APIs and the per-CRTC debugfs `nv_crc/flip_threshold` file.

## Risks
CRC context flipping is time-sensitive and uses try-locking to avoid missing vblank events. One frame is intentionally lost on context switches. Source changes can force `flush_disable` because output resource reprogramming cannot happen in the same flush as CRC disable. Notifier memory is manually mapped and must be freed on all error paths.

## Test/Build Signals
Requires `CONFIG_DEBUG_FS` for build inclusion. Runtime signals include correct source enumeration, successful CRC capture for `rg` and output sources, monotonic frame reporting with expected one-frame gaps at context flips, working flip-threshold debugfs control, and no notifier overflow or timeout logs.
