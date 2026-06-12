# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/disp/dp.c

## Purpose
This file implements nouveau's DisplayPort output wrapper: AUX transfers, AUX power control, output construction, link training, LTTPR handling, BIOS script execution around training, and DP-specific release/disable behavior.

## Important APIs/Data Structures
- `struct lt_state` carries the active link-training state, including sink status bytes, lane configuration, post-cursor2 state, and LTTPR repeater index.
- `nvkm_dp_new()` builds a DP `nvkm_outp`, resolves the AUX channel, parses required DP VBIOS data, and initializes the DP mutex.
- `nvkm_dp_enable()` controls AUX monitoring and eDP panel power GPIO handling.
- `nvkm_dp_train()` is the main training entry point exposed through `nvkm_outp_func.dp.train`.
- `nvkm_dp_disable()` runs the DisableLT VBIOS script for a given output/resource pair.

## Control Flow
Training chooses the requested rate, locks `outp->dp.mutex`, programs desired DP state into `ior->dp`, executes spread and before-training BIOS scripts, configures source links, and calls `nvkm_dp_train_link()`. Link training writes sink lane count/rate registers, then trains each LTTPR and finally the sink. Clock recovery uses training pattern 1, repeated drive/sense cycles, voltage swing limits, and abort conditions. Channel equalization selects TPS2/TPS3/TPS4 depending on DPCD/LTTPR capabilities, adjusts drive levels, and checks CR, EQ, symbol lock, and interlane alignment. Completion disables the training pattern and runs the after-training script.

## Dependencies
The file depends on `dp.h`, `conn.h`, `head.h`, `ior.h`, DRM DP definitions, BIOS init/table helpers, GPIO, I2C AUX helpers, and NVIF event definitions. It relies on per-generation `ior->func->dp` hooks for source-side link, pattern, power, drive, audio-symbol, active-symbol, and watermark programming.

## Integration Points
`nv50_disp_oneinit()` selects `nvkm_dp_new()` for DCB DP outputs. Higher display code calls the function-table `dp.aux_pwr`, `dp.aux_xfer`, `dp.train`, and `dp.drive` hooks. Output inheritance can call `nvkm_dp_disable()` to clear stale firmware DP routing.

## Risks
DP training is timing-sensitive and hardware-specific. Incorrect DPCD rate selection, lane mapping, LTTPR ordering, or BIOS script selection can break display bring-up. eDP AUX power toggles a panel GPIO and sleeps unconditionally, so regressions can affect resume latency or other shared outputs. The Ampere IED workaround intentionally changes script ordering for newer cards.

## Test/Build Signals
Build signals include all generation DP function tables that satisfy the hooks used here. Runtime signals include successful AUX transactions, DPCD reads, link-training debug traces, stable eDP resume, and absence of `training failed` messages during modesets and retrains.
