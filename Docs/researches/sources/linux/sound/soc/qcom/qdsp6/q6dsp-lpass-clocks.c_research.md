# Research: sources/linux/sound/soc/qcom/qdsp6/q6dsp-lpass-clocks.c

## Purpose
`q6dsp-lpass-clocks.c` implements a common Linux clock-provider wrapper for QDSP6-controlled LPASS clocks. It exposes DT-addressable `clk_hw` objects whose prepare/unprepare operations either set clock frequency through DSP or vote/unvote hardware blocks through DSP service callbacks supplied by a descriptor.

## Important APIs and Data Structures
The exported entry point is `q6dsp_clock_dev_probe()`.

`struct q6dsp_clk` stores the device, DSP clock ID, DT-supplied attributes, cached rate, vote handle, and `clk_hw`. `struct q6dsp_cc` stores the device, a fixed `clks[Q6DSP_MAX_CLK_ID]` lookup table, and a `q6dsp_clk_desc`. Two clk ops tables exist: `clk_q6dsp_ops` for rate-bearing clocks and `clk_vote_q6dsp_ops` for vote-only block clocks.

## Control Flow
Probe obtains match data as `q6dsp_clk_desc`, allocates the clock controller, then iterates descriptor clock entries. Each descriptor entry creates a `q6dsp_clk`, sets its DSP ID and initial rate, selects set-rate or vote ops based on whether `.rate` is nonzero, registers the hardware clock, stores it by logical ID, and finally registers an OF clock provider.

Consumers call `clk_prepare()` or `clk_unprepare()`. Rate clocks call descriptor `lpass_set_clk()` with the cached rate on prepare and frequency 0 on unprepare. Vote clocks call descriptor `lpass_vote_clk()` and save the returned handle, then call `lpass_unvote_clk()` with that handle. `q6dsp_of_clk_hw_get()` validates DT args, records the requested attribute in the clock object, and returns the `clk_hw`.

## Dependencies
The file depends on the Linux common clock framework, platform/OF APIs, DT LPASS port bindings for attribute values, and `q6dsp-lpass-clocks.h` for descriptor definitions. Actual DSP operations are delegated through function pointers, often backed by AFE APIs.

## Integration Points
Platform drivers for specific qdsp6 LPASS clock controllers can use `q6dsp_clock_dev_probe()` as their probe function with match data describing clocks and callback functions. Device-tree clients request clocks by logical ID and attribute through the provider.

## Risks
`Q6DSP_MAX_CLK_ID` is a fixed table bound; descriptor IDs must stay below it. `q6dsp_of_clk_hw_get()` mutates `attributes` on the shared clock object per lookup, so multiple consumers of the same logical clock with different attributes could interfere. `clk_q6dsp_determine_rate()` accepts any requested rate without validation, relying on firmware or users to tolerate invalid rates.

## Test and Build Signals
Build signals include clock framework registration and descriptor type correctness. Runtime signals include successful OF clock lookup, prepare/unprepare DSP command success, valid vote handles, and visible clock enable/disable behavior in attached audio paths.
