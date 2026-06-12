# Research: sources/linux/drivers/media/platform/qcom/iris/iris_platform_qcs8300.h

## Purpose
This header supplies the QCS8300-specific instance capability fragment included by `iris_platform_gen2.c`.

## Important APIs/data structures
It defines `platform_inst_cap_qcs8300`, a `struct platform_inst_caps` with 96x96 minimum resolution, 4096x4096 maximum dimensions, 4096x2176 macroblock-per-frame limit, VPP/FW cycle estimates, zero COMV count, and maximum/default operating frame-rate limits inherited from common constants.

## Control flow
There is no executable control flow. The struct is referenced by `qcs8300_data.inst_caps`.

## Dependencies
The header depends on `struct platform_inst_caps` and `MAXIMUM_FPS` from `iris_platform_common.h`, through the including Gen2 platform file.

## Integration points
`iris_vb2.c` validates session resolution and per-instance macroblocks using this struct. `iris_venc.c` uses its frame-rate limits. `iris_utils.c` uses QCS8300 core limits from the containing platform descriptor for aggregate checks.

## Risks
The file has no include of `iris_platform_common.h` itself, so it relies on include ordering. Its smaller limits must remain synchronized with QCS8300 firmware and firmware name in `qcs8300_data`.

## Test/build signals
Build tests validate include ordering. Runtime tests should verify 4K-class decode/encode acceptance, oversize resolution rejection, and frame-rate/resource validation on the QCS8300 compatible.
