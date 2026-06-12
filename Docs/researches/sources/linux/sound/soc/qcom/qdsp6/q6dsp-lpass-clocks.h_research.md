# Research: sources/linux/sound/soc/qcom/qdsp6/q6dsp-lpass-clocks.h

## Purpose
`q6dsp-lpass-clocks.h` defines the descriptor interface used by qdsp6 LPASS clock provider drivers. It lets SoC-specific code describe logical clocks and supply DSP callbacks for setting rates or voting LPASS hardware blocks.

## Important APIs and Data Structures
`struct q6dsp_clk_init` describes one clock with Linux logical ID, DSP clock/block ID, name, and optional initial rate. `Q6DSP_VOTE_CLK()` is a convenience initializer for vote-only clocks. `struct q6dsp_clk_desc` groups an array of clock initializers and function pointers: `lpass_set_clk()`, `lpass_vote_clk()`, and `lpass_unvote_clk()`. The probe helper `q6dsp_clock_dev_probe()` is declared.

## Control Flow
There is no runtime control flow in the header. Descriptors are consumed by `q6dsp-lpass-clocks.c`, which registers clock hardware and invokes the function pointers during clock prepare/unprepare.

## Dependencies
The header relies on platform-device, device, and integer types being available in including files. Implementations usually include Linux platform and clock headers before this header.

## Integration Points
SoC clock provider drivers pass `q6dsp_clk_desc` through OF match data. AFE-backed descriptors can connect the function pointers to `q6afe_set_lpass_clock()` and LPASS core vote helpers.

## Risks
Function pointers must match the firmware transport being used; a mismatched descriptor can register clocks that fail at prepare time. The header does not encode valid ID ranges or attributes; those are enforced in the implementation and DT bindings.

## Test and Build Signals
Build validation is descriptor initialization compiling cleanly. Runtime validation is successful provider probe and successful `clk_prepare()`/`clk_unprepare()` from audio clients.
