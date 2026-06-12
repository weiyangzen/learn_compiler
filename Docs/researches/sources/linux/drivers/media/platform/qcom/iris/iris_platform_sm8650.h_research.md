# Research: sources/linux/drivers/media/platform/qcom/iris/iris_platform_sm8650.h

## Purpose
This header contains SM8650-specific reset-name fragments consumed by the Gen2 platform data.

## Important APIs/data structures
It defines `sm8650_clk_reset_table` with `bus` and `core`, and `sm8650_controller_reset_table` with `xo`. These map to reset controls requested during probe.

## Control flow
There is no executable control flow. `sm8650_data` references the arrays and their sizes.

## Dependencies
The arrays are plain string tables and rely on `iris_platform_gen2.c` for inclusion into the platform descriptor.

## Integration points
`iris_probe.c` calls `iris_init_resets()`, which requests both clock resets and controller resets when `controller_rst_tbl_size` is nonzero. `iris_vpu3x.c` uses the controller reset table during the VPU33 controller power-off sequence.

## Risks
Reset names must match device-tree bindings exactly. SM8650's controller reset path is more involved than SM8550, so missing or wrong reset entries can leave the controller or NoC in an inconsistent state across suspend/resume or firmware restart.

## Test/build signals
Build signals are minimal. Runtime validation is successful SM8650 probe, controller power-off/on, system-error recovery, and suspend/resume without reset-control errors.
