# Research: sources/linux/drivers/media/platform/qcom/iris/iris_vpu3x.c

## Purpose
This file defines VPU3/VPU33/VPU35 hardware power sequencing and operation tables. It handles hardware power-collapse checks, NoC/LPI shutdown handshakes, AHB bridge resets, controller reset paths, VPU35 hardware clock setup, and operation dispatch.

## Important APIs/data structures
Important helpers include `iris_vpu3x_hw_power_collapsed()`, `iris_vpu3_power_off_hardware()`, `iris_vpu33_power_off_hardware()`, `iris_vpu33_power_off_controller()`, `iris_vpu35_power_on_hw()`, and `iris_vpu35_power_off_hw()`. Exported operation tables are `iris_vpu3_ops`, `iris_vpu33_ops`, and `iris_vpu35_ops`.

## Control flow
Power-off paths check whether hardware is already collapsed, force clocks running if needed, poll VPP pipe idle status, perform NoC reset or LPI handshakes, reset AHB bridges, and then disable hardware power. VPU33 additionally performs controller NoC and XO reset sequencing. VPU35 enables hardware power domain plus AXI, freerun, and hardware clocks.

## Dependencies
It depends on iopoll, reset, Iris instance/core structures, resource helpers, common VPU functions, and register definitions.

## Integration points
`iris_platform_gen2.c` assigns these ops to SM8550, SM8650, and SM8750 variants. Core init/deinit uses the operation table for controller and hardware power sequencing.

## Risks
Timeouts during LPI or idle polling fall through to power-disable cleanup, which may hide partial shutdown issues except for logs. The VPU33 controller path depends on controller reset tables provided only by SM8650-style data.

## Test/build signals
Runtime validation should include firmware boot/shutdown loops, system-error recovery, suspend/resume, SM8650 controller reset, SM8750 VPU35 clocks, and stress tests that exercise multi-pipe idle polling.
