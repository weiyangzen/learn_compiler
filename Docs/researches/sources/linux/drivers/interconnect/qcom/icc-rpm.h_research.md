# Research: sources/linux/drivers/interconnect/qcom/icc-rpm.h

## Purpose
`icc-rpm.h` defines the shared data model and helper prototypes for Qualcomm SMD RPM interconnect providers.

## Important APIs/Data Structures
It defines RPM request type constants, `enum qcom_icc_type`, `struct rpm_clk_resource`, `struct qcom_icc_provider`, `struct qcom_icc_qos`, `struct qcom_icc_node`, and `struct qcom_icc_desc`. It declares reusable RPM clock descriptors, `qnoc_probe()`, `qnoc_remove()`, SMD availability/send helpers, and `qcom_icc_rpm_set_bus_rate()`.

## Control Flow
The header has no executable flow. SoC descriptor files fill `qcom_icc_node` and `qcom_icc_desc`; `icc-rpm.c` consumes them to create providers, aggregate votes, program QoS, and communicate with RPM.

## Dependencies
It depends on SMD RPM headers, Qualcomm RPM interconnect dt-bindings, clock APIs, interconnect provider structures, and platform devices.

## Integration Points
`icc-rpm.c` is the main implementation. `icc-rpm-clocks.c` defines the extern clock resources. SMD RPM SoC files outside this work item include this header for descriptors.

## Risks
The structures combine immutable descriptor fields and mutable runtime aggregate/cache fields, so static descriptor reuse must be controlled. Coefficient defaults are applied at probe time; missing or zero buswidth/channel data can distort rate calculations.

## Test/Build Signals
Compilation of `icc-rpm.c`, `icc-rpm-clocks.c`, and SMD RPM SoC descriptors validates this contract. Runtime verification checks RPM bandwidth and bus clock requests derived from these structures.
