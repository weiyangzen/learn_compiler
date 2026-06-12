# Research: sources/linux/drivers/media/platform/qcom/iris/iris_power.c

## Purpose
This file scales per-session and aggregate Iris power requirements. It computes DDR interconnect votes and OPP clock rates from queued input data, frame dimensions, and platform-specific VPU frequency formulas.

## Important APIs/data structures
The exported API is `iris_scale_power()`. Internal helpers are `iris_calc_bw()`, `iris_set_interconnects()`, `iris_vote_interconnects()`, `iris_set_clocks()`, and `iris_scale_clocks()`. It updates `inst->power.icc_bw`, `inst->power.min_freq`, `inst->max_input_data_size`, and aggregate `core->power.clk_freq`.

## Control flow
`iris_scale_power()` resumes runtime PM if needed, scales clocks based on the largest queued source buffer, then votes interconnect bandwidth. Clock and interconnect aggregation iterate all sessions under `core->lock`, ignoring instances without observed input data.

## Dependencies
It depends on V4L2 mem2mem buffer queues, runtime PM, platform bandwidth tables, `vpu_ops->calc_freq`, `iris_opp_set_rate()`, and `iris_set_icc_bw()`.

## Integration points
Decoder and encoder qbuf paths call this before queueing buffers to firmware. Stream-on paths also trigger scaling. Resource code performs the actual OPP and interconnect programming.

## Risks
Bandwidth uses `DEFAULT_FPS`, so encoder-specific frame-rate changes affect MBPS checks but not DDR vote calculation here. If no input data is queued, clocks are not raised. `iris_scale_power()` currently ignores the return value of the initial call in `iris_vb2_start_streaming()`.

## Test/build signals
Runtime tests should cover multiple concurrent sessions, queued input of varied sizes, autosuspend/resume, and checking OPP/interconnect votes through tracepoints or debug instrumentation.
