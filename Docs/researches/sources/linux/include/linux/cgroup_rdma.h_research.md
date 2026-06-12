# Research: sources/linux/include/linux/cgroup_rdma.h

## Purpose
Declares RDMA cgroup accounting interfaces for limiting RDMA HCA handles and HCA objects per cgroup.

## Important APIs/Data Structures
- `enum rdmacg_resource_type` distinguishes `RDMACG_RESOURCE_HCA_HANDLE` and `RDMACG_RESOURCE_HCA_OBJECT`.
- `struct rdma_cgroup` embeds `cgroup_subsys_state` plus device list and lock.
- `struct rdmacg_device` contains a device list node, name, registered flag, and pool array.
- `rdmacg_register_device()` and `rdmacg_unregister_device()` manage device accounting visibility.
- `rdmacg_try_charge()` and `rdmacg_uncharge()` account resource usage.

## Control Flow
RDMA drivers register a device, charge the current cgroup before creating limited resources, store the charged `rdma_cgroup`, and uncharge when the resource is destroyed. Device unregister removes it from accounting.

## Dependencies
Includes `linux/cgroup.h`, so it depends on cgroup core structures and config handling.

## Integration Points
RDMA subsystem drivers use this API to integrate with the `rdma` cgroup subsystem listed in `cgroup_subsys.h`.

## Risks
Charges must be paired with uncharges for the same device/resource type/count. Device unregister racing with outstanding resources requires careful lifetime handling. Callers must handle charge failures before allocating kernel or hardware resources.

## Test/Build Signals
Build signals include missing cgroup or RDMA config definitions. Runtime tests should cover device register/unregister, per-resource limits, charge failure unwinding, uncharge, and cgroup migration/teardown interactions.
