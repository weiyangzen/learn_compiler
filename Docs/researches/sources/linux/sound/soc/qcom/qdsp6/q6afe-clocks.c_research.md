# Research: sources/linux/sound/soc/qcom/qdsp6/q6afe-clocks.c

## Purpose

This file registers a QDSP6 AFE-backed clock provider for LPASS clocks. It describes available LPASS clock ids, default rates, and vote clocks, then binds them to common Q6DSP clock-provider helpers through a platform driver.

## Important APIs/data structures

- `Q6AFE_CLK(id)` creates a `struct q6dsp_clk_init` entry mapping Linux clock id/name to the corresponding `Q6AFE_*` DSP clock id with a default 19.2 MHz rate.
- `q6afe_clks[]` lists MI2S, PCM, TDM, MCLK, internal codec, WSA, VA, TX, RX, and vote-style LPASS clocks.
- `Q6DSP_VOTE_CLK()` entries describe vote clocks for LPASS AV timer, hardware macro, and digital codec blocks.
- `q6dsp_clk_q6afe` is the descriptor passed to the common clock probe helper; it supplies the clock list and q6afe operations for set, vote, and unvote.
- `q6afe_clock_device_id[]` matches `qcom,q6afe-clocks`.
- `q6afe_clock_platform_driver` calls `q6dsp_clock_dev_probe`.

## Control flow

At platform-device probe, device-tree matching attaches `q6dsp_clk_q6afe` as match data. The common `q6dsp_clock_dev_probe()` registers Linux clock framework entries backed by Q6AFE operations. Consumers later prepare, set rates, or vote clocks through the common clock framework, which calls the q6afe set/vote/unvote callbacks in the descriptor.

## Dependencies

The file depends on dt-bindings for Q6AFE clock ids, Linux clock provider and platform driver APIs, the common Q6DSP LPASS clock helper header, and `q6afe.h` for the DSP clock operations.

## Integration points

This is a bridge between device-tree clock consumers and Q6AFE firmware clock control. ASoC DAIs and machine drivers can reference these clocks by names derived from the ids. The descriptor delegates implementation to `q6afe_set_lpass_clock()`, `q6afe_vote_lpass_core_hw()`, and `q6afe_unvote_lpass_core_hw()`.

## Risks

The default `rate = 19200000` is broad and may not match every consumer's final desired rate; consumers must set rates when needed. The macro uses C stringification of ids, so clock names are tightly coupled to dt-binding token names. Missing ids in `q6afe_clks[]` make corresponding device-tree clock requests fail even if firmware supports them.

## Test/build signals

Build signals include successful compilation with q6dsp clock helpers and q6afe symbols. Runtime signals include platform binding to `qcom,q6afe-clocks`, successful clock registration, consumer clock lookup by id/name, and Q6AFE command success when rates are set or hardware blocks are voted.
