# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/accessories/link_dp_cts.c

## Purpose
- Implements DisplayPort compliance-test support for automated DPCD requests, link retraining, PHY/controller test patterns, audio test data capture, and preferred link/training settings.
- Acts as a test-harness bridge between DP receiver requests and the display core's link training, PHY, stream, clock, audio, and DPCD programming services.

## Important APIs/Data Structures
- `get_link_rate_from_test_link_rate()` translates DP compliance DPCD link-rate encodings to `enum dc_link_rate`.
- `dp_retrain_link_dp_test()` performs live retraining for a requested `struct dc_link_settings`, including DPMS off/on sequencing, encoder resource updates, clock/audio reprogramming, HPO control changes, and stream update calls.
- `dp_test_send_link_training()`, `dp_test_get_audio_test_data()`, and `dp_test_send_phy_test_pattern()` handle the major automated test request classes.
- `set_crtc_test_pattern()` programs controller/display test patterns and bit-depth reduction through timing generator, OPP, or HWSS callbacks.
- `dp_handle_automated_test()`, `dp_set_test_pattern()`, `dp_set_preferred_link_settings()`, and `dp_set_preferred_training_settings()` are the exported entry points declared by `link_dp_cts.h`.

## Control Flow
- Automated test handling reads `DP_TEST_REQUEST`, services link-training, link-test-pattern, audio, and PHY-test bits, and writes `DP_TEST_RESPONSE` ACKs when the request is accepted.
- Link-training tests read requested lane count/rate from DPCD, update verified link capability, and retrain the link through the test retrain helper.
- PHY tests read requested pattern and lane adjustments from DPCD, translate 8b/10b or 128b/132b lane settings, optionally read custom/square pattern bytes, program lane settings, blank the stream, set hardware test pattern, and update receiver DPCD pattern registers.
- Non-PHY video patterns update stream color space/MSA/VSC infoframes, lock/unlock double-buffering or DMUB hardware locks, program CRTC patterns, and track `link->test_pattern_enabled/current/pending` state.
- Preferred settings are stored on `dc_link`; if the link is active DP without a passive dongle and immediate retrain is allowed, the code decides settings and retrains.

## Dependencies
- Depends on DPCD helpers, DP training, DP PHY pattern programming, fixed VS/PE retimer helpers, link capability logic, DPMS, link resources, resource programming, DM helpers, DMUB hardware lock manager, clock manager, and stream/audio/HWSS callbacks.
- Uses many DP DPCD register constants and unions such as `test_request`, `test_response`, `phy_test_pattern`, `lane_adjust`, audio test structures, and training pattern encodings.
- Relies on the current DC state, pipe contexts, link hardware resources, stream timing/color metadata, and link service callbacks.

## Integration Points
- Invoked from DP HPD/IRQ compliance paths when a sink or test fixture sets automated test DPCD bits.
- Integrates with `link_dp_trace` only indirectly through broader link-training flows; this file focuses on test execution and state changes.
- Coordinates with HWSS, resource allocation, audio programming, HPO acquisition, DMUB locking, and DPCD receiver state so compliance requests affect both transmitter and receiver.

## Risks
- The file manipulates live stream state, clocks, audio, DPMS, and hardware locks; ordering mistakes can blank displays, lose audio setup, or leave double-buffer locks held.
- DPCD-driven inputs are external; invalid link rates assert, unsupported patterns return false, and pattern-size handling must match DP spec registers.
- PHY test patterns intentionally blank streams and alter receiver link-quality registers; cleanup back to video mode must restore state and unblank correctly.
- Preferred retraining skips non-DP/passive-dongle/off-backend cases; callers may misinterpret stored settings as already applied.
- The code branches heavily on 8b/10b vs 128b/132b encoding, fixed retimer capability, HPO state, ODM pipes, and DMUB lock mode, so regression risk is broad.

## Test/Build Signals
- Build coverage comes from `LINK_ACCESSORIES` and should catch missing declarations from protocol/HWSS/resource headers.
- Runtime compliance signals include correct ACK writes to `DP_TEST_RESPONSE`, successful link retraining to requested lane/rate, expected PHY waveform/test pattern output, audio test data population, and restoration to video mode.
- Useful diagnostics are DP compliance test equipment results, DPCD reads/writes around pattern registers, absence of stuck DPMS-off streams, and no lingering `test_pattern_enabled` after video-mode reset.
