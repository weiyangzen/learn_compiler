# Research: sources/linux/sound/soc/qcom/qdsp6/q6prm-clocks.c

## Purpose

`q6prm-clocks.c` exposes AudioReach/Q6PRM-controlled LPASS clocks as a Linux clock provider. It maps public LPASS clock IDs to Q6PRM resource-manager IDs and delegates clock set/vote/unvote operations to `q6prm.c`.

## Important APIs/Data Structures

- `Q6PRM_CLK(id)` creates `struct q6dsp_clk_init` entries with a default 19.2 MHz rate.
- `q6prm_clks[]` enumerates MI2S bit/external clocks, codec macro clocks, WSA/VA/TX/RX core clocks, and two vote-only LPASS hardware resources.
- `q6dsp_clk_q6prm` is a `struct q6dsp_clk_desc` binding the table to `q6prm_set_lpass_clock()`, `q6prm_vote_lpass_core_hw()`, and `q6prm_unvote_lpass_core_hw()`.
- The OF match entry uses `qcom,q6prm-lpass-clocks`.

## Control Flow

The platform driver probes through `q6dsp_clock_dev_probe()`. That shared helper consumes the `q6dsp_clk_desc`, registers clocks for the Q6PRM child device, and routes clock framework operations back into PRM command helpers.

## Dependencies

The file depends on `q6dsp-lpass-clocks.h`, `q6prm.h`, LPASS DT binding IDs, the platform bus, OF matching, and the common Q6DSP clock provider implementation.

## Integration Points

Machine drivers and codec drivers use the clock framework or `snd_soc_dai_set_sysclk()` paths that eventually request these clocks. The parent Q6PRM device is populated by `q6prm.c`.

## Risks

Clock ID mismatches between DT bindings, Q6PRM constants, and DSP firmware can request the wrong resource. Vote clocks do not carry normal rates, so consumers must distinguish resource votes from frequency-programmed clocks.

## Test/Build Signals

Build requires the QDSP6 clock helper and Q6PRM symbols. Runtime signals include a probed `q6prm-lpass-clock` device, registered LPASS clock names, and successful DSP clock request/release responses when audio backends start and stop.
