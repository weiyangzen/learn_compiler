# Research: sources/linux/include/linux/rpmsg/qcom_glink.h

## Purpose
This header exposes Qualcomm GLINK rpmsg integration hooks, including subsystem restart notification and SMEM-backed GLINK registration.

## Important APIs/Data Structures
The opaque type is `struct qcom_glink_smem`. Public APIs are `qcom_glink_ssr_notify()`, `qcom_glink_smem_register()`, and `qcom_glink_smem_unregister()`. Stubs are provided when the relevant GLINK configs are disabled.

## Control Flow
Platform code registers a GLINK SMEM transport against a parent device and device-tree node, uses the returned handle for lifetime management, and unregisters it on teardown. Subsystem restart events can be forwarded by name through `qcom_glink_ssr_notify()`.

## Dependencies
The file depends on `linux/device.h` and an externally declared `struct device_node`. Availability is gated by `CONFIG_RPMSG_QCOM_GLINK` and `CONFIG_RPMSG_QCOM_GLINK_SMEM`.

## Integration Points
This header is used by Qualcomm platform drivers that instantiate GLINK transports over shared memory and coordinate with rpmsg clients. Device-tree nodes describe the SMEM transport endpoint.

## Risks
Disabled stubs silently no-op or return `NULL`; callers must handle missing transport support. Lifetime is opaque, so unregister must match successful register and not run on arbitrary pointers.

## Test/Build Signals
Build both enabled and disabled GLINK/SMEM configurations. Runtime checks should cover register failure, unregister paths, and SSR notification dispatch.
