# Research: sources/linux/drivers/infiniband/core/uverbs_std_types_flow_action.c

## Purpose

`uverbs_std_types_flow_action.c` defines the standard flow action uverbs object and its destroy method. It does not implement creation; provider or other uAPI extensions are expected to create flow actions, while this core file supplies common destruction semantics.

## Important APIs and Data Structures

The key function is `uverbs_free_flow_action()`, which destroys an `ib_flow_action` through the provider. The file declares `UVERBS_METHOD_FLOW_ACTION_DESTROY` and `UVERBS_OBJECT_FLOW_ACTION` with `UVERBS_TYPE_ALLOC_IDR()`.

Important structures include `ib_flow_action`, `ib_uobject`, and the destroy handle attribute `UVERBS_ATTR_DESTROY_FLOW_ACTION_HANDLE`.

## Control Flow

Destroy begins in the common uverbs framework when userspace supplies the flow action handle with `UVERBS_ACCESS_DESTROY`. The standard destroy method itself uses the default no-op destroy handler; actual cleanup reaches `uverbs_free_flow_action()`. That destructor checks `action->usecnt`, returns `-EBUSY` if still attached, and otherwise calls provider `destroy_flow_action()`.

## Dependencies

The file depends on `rdma_core.h`, `uverbs.h`, and `rdma/uverbs_std_types.h`. It requires the provider callback `destroy_flow_action` before the object is exposed through `uverbs_def_obj_flow_action[]`.

## Integration Points

The object definition is included by `uverbs_uapi.c` in the core uAPI chain. Flow action objects can be referenced by flow steering or driver-specific methods outside this file. Their lifetime is coordinated through the uobject IDR and the action use count.

## Risks

The main risk is allowing destruction while a flow action remains referenced by flows or other provider resources. The use count is the local guard, but correctness depends on all integration sites incrementing and decrementing it consistently. Provider-specific create methods must use the same object type and destructor contract.

## Test and Build Signals

Tests should cover destroy success, busy destroy while the action is attached, provider `destroy_flow_action` failure, and absence of provider support. Build signals include the flow action object being present only when the provider exposes the required destroy op.
