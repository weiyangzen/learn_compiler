# Research: sources/linux/include/linux/rpmsg/qcom_smd.h

## Purpose
This header provides Qualcomm SMD rpmsg edge registration hooks.

## Important APIs/Data Structures
The opaque type is `struct qcom_smd_edge`. The public APIs are `qcom_smd_register_edge()` and `qcom_smd_unregister_edge()`, with disabled-config stubs returning `NULL` or no-oping.

## Control Flow
Qualcomm platform code registers an SMD edge from a parent device and device-tree node. The implementation creates the transport-side object that exposes rpmsg channels; teardown unregisters the edge.

## Dependencies
The header depends on `linux/device.h` and `CONFIG_RPMSG_QCOM_SMD`. The device-tree type is forward-used through `struct device_node`.

## Integration Points
It connects Qualcomm SMD transport setup code to the generic rpmsg framework, allowing SMD channels to appear as rpmsg devices.

## Risks
Callers must handle `NULL` on disabled or failed registration. The opaque lifetime makes double-unregister and unregister-after-failed-register common integration hazards.

## Test/Build Signals
Build with `CONFIG_RPMSG_QCOM_SMD` enabled and disabled. Runtime signals include successful edge creation, channel enumeration, and clean removal.
