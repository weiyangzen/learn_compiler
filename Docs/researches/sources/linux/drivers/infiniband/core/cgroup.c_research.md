# Research: sources/linux/drivers/infiniband/core/cgroup.c

## Purpose

`cgroup.c` bridges RDMA core devices and RDMA cgroup resource accounting. It registers/unregisters RDMA devices with the cgroup controller and exposes charge/uncharge helpers for RDMA resources allocated against an `ib_rdmacg_object`.

## Important APIs and Data Structures

- `ib_device_register_rdmacg(struct ib_device *device)` assigns `device->cg_device.name` and registers the device with `rdmacg_register_device()`.
- `ib_device_unregister_rdmacg(struct ib_device *device)` unregisters the device from RDMA cgroup tracking.
- `ib_rdmacg_try_charge(struct ib_rdmacg_object *cg_obj, struct ib_device *device, enum rdmacg_resource_type resource_index)` attempts to charge a resource to the current cgroup/device pair and is exported.
- `ib_rdmacg_uncharge(...)` releases a prior charge and is exported.
- `device->cg_device` is the cgroup-facing device object embedded in `struct ib_device`.
- `cg_obj->cg` stores the charged cgroup reference used later for uncharge.

## Control Flow

Device registration flow:

1. Before exposing a device to userspace, RDMA core calls `ib_device_register_rdmacg()`.
2. The function sets the cgroup device name from `device->name`.
3. It passes the embedded cgroup device to `rdmacg_register_device()`.

Resource accounting flow:

1. An allocation path calls `ib_rdmacg_try_charge()` with an RDMA cgroup object, the device, and resource type.
2. The RDMA cgroup core attempts the charge and stores the charged cgroup in `cg_obj->cg`.
3. On successful cleanup, the caller invokes `ib_rdmacg_uncharge()` with the same object/device/resource type.

Device unregister flow occurs after user allocations are prevented and resources have been deallocated, avoiding accounting leaks.

## Dependencies

- Local `core_priv.h` provides RDMA core internal declarations and cgroup-related fields.
- RDMA cgroup APIs: `rdmacg_register_device()`, `rdmacg_unregister_device()`, `rdmacg_try_charge()`, and `rdmacg_uncharge()`.
- `enum rdmacg_resource_type` defines the tracked resource classes.

## Integration Points

- RDMA device lifecycle code calls the register/unregister helpers around userspace exposure.
- RDMA resource allocation paths call the charge helper before committing resources.
- RDMA resource destruction paths call the uncharge helper to balance accounting.
- Exported symbols allow other RDMA core modules and drivers to use common accounting behavior.

## Risks

- Registration must happen before userspace can allocate resources, or allocations can escape accounting.
- Unregistration must happen after allocations are impossible and existing resources are deallocated, or uncharge paths may reference an unregistered cgroup device.
- Charge and uncharge calls must be balanced by callers; this file does not add extra guardrails beyond delegating to RDMA cgroup core.
- `cg_obj->cg` must remain valid between charge and uncharge, which depends on correct `ib_rdmacg_object` lifetime management by callers.

## Test and Build Signals

- Build coverage checks that `struct ib_device` still embeds `cg_device` and `struct ib_rdmacg_object` still exposes `cg`.
- Functional tests should allocate RDMA resources under limited cgroups and verify `ib_rdmacg_try_charge()` denies resources when limits are exceeded.
- Teardown tests should verify no resource accounting leaks remain after device removal and object destruction.
- Exported symbol usage is a signal that allocation paths are wired through common cgroup accounting instead of open-coding calls.
