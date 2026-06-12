# Research: sources/linux/drivers/interconnect/qcom/icc-rpm-clocks.c

## Purpose
`icc-rpm-clocks.c` defines reusable SMD RPM clock resource descriptors for older Qualcomm interconnect providers.

## Important APIs/Data Structures
It exports constant `struct rpm_clk_resource` instances such as `aggre1_clk`, `aggre2_clk`, `bimc_clk`, `bus_0_clk`, `bus_1_clk`, `bus_2_clk`, `gpu_mem_2_clk`, `mem_1_clk`, `mmaxi_0_clk`, `mmaxi_1_clk`, `qup_clk`, and branch-clock variants `aggre1_branch_clk` and `aggre2_branch_clk`.

## Control Flow
There is no runtime control flow. Each descriptor statically defines an RPM resource type, clock ID, and optional branch flag. Providers reference these descriptors when calculating and sending bus clock rates.

## Dependencies
The file depends on Qualcomm SMD RPM resource constants and `icc-rpm.h` for `struct rpm_clk_resource`.

## Integration Points
Older SMD RPM SoC descriptors use these exported constants in their `qcom_icc_desc` or node definitions. `icc-rpm.c` consumes them through `qcom_icc_rpm_set_bus_rate()`.

## Risks
Incorrect resource type or clock ID values would send rates to the wrong RPM resource. The descriptors are shared constants, so provider-specific exceptions need distinct descriptors rather than mutating these.

## Test/Build Signals
The file is linked into `icc-smd-rpm.o` under `CONFIG_INTERCONNECT_QCOM_SMD_RPM`. Link success validates exports used by SoC descriptor files.
