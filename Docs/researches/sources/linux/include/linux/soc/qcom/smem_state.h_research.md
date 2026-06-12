# Research: sources/linux/include/linux/soc/qcom/smem_state.h

## Purpose
Defines Qualcomm SMEM state providers and consumers, allowing drivers to update bit-based state shared through SMEM-backed signaling.

## Important APIs/Data Structures
`struct qcom_smem_state_ops` provides an `update_bits` callback. Consumers get a state with `qcom_smem_state_get()` or devm variant, then update masked bits. Providers register/unregister with `qcom_smem_state_register()` and `_unregister()`. Disabled builds return `ERR_PTR(-EINVAL)` or `-EINVAL`.

## Control Flow
A provider registers state operations. Consumers resolve a named connection, update masks/values as their state changes, and put the state or rely on devres cleanup.

## Dependencies
Depends on device/device-node types, error pointers, and `CONFIG_QCOM_SMEM_STATE`.

## Integration Points
Qualcomm remoteproc, power, and subsystem-notification drivers use SMEM state bits as cross-processor signals.

## Risks
Bit assignments come from firmware or device tree; wrong bits signal the wrong state. Non-devm users must balance get/put and callers must handle absent providers.

## Test/Build Signals
Build signals include enabled and disabled SMEM state configs. Runtime signals include named lookup, update callbacks receiving expected masks/values, and remote endpoints reacting.
