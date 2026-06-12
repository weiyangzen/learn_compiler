# Research: sources/linux/drivers/remoteproc/qcom_wcnss.h

## Purpose
`qcom_wcnss.h` is the local header shared by the WCNSS remoteproc driver and Iris helper. It defines regulator metadata and declares the Iris lifecycle functions.

## Important APIs/Data Structures
`struct wcnss_vreg_info` names a supply and describes optional minimum/maximum voltage, load in microamps, and a `super_turbo` flag. The declared Iris APIs are `qcom_iris_probe()`, `qcom_iris_remove()`, `qcom_iris_enable()`, and `qcom_iris_disable()`.

## Control Flow
The WCNSS driver consumes regulator descriptor arrays from SoC data and Iris data. During probe, WCNSS calls `qcom_iris_probe()` to create the Iris child device and discover XO rate requirements. During start and cleanup it calls enable/disable/remove around WCNSS boot.

## Dependencies
The header forward-declares `struct qcom_iris` and `struct qcom_wcnss`; users also need kernel device and boolean types from their own includes. It has no direct includes, making it lightweight but dependent on include order for `struct device` and `bool` visibility.

## Integration Points
The regulator info structure is shared between WCNSS platform descriptors and Iris variant descriptors. The Iris API is implemented by `qcom_wcnss_iris.c` and consumed by `qcom_wcnss.c`.

## Risks
The include guard is spelled `__QCOM_WNCSS_H__`, which differs from the filename spelling but remains internally consistent. Lack of explicit forward declaration for `struct device` and no include for `stdbool`/kernel bool means this header assumes Linux kernel include context. The `super_turbo` field is defined here but not used by the listed WCNSS/Iris implementation.

## Test/Build Signals
Compile both WCNSS and Iris users to confirm the header’s include-order assumptions. Runtime validation is indirect through WCNSS probe/start and Iris regulator setup.
