# Research: sources/linux/drivers/infiniband/hw/mlx5/qos.c

## Purpose

`qos.c` exposes a mlx5 userspace verbs object for packet-pacing rate-limit entries. It validates that packet pacing is supported, allocates a rate-limit index through mlx5 core QoS helpers, returns that index to userspace, and removes the rate-limit entry when the uobject is destroyed.

## Important APIs/Data Structures

- `pp_is_supported()` checks the device capability bits required for the packet-pacing object: general QoS, packet pacing, and packet-pacing UID support.
- `UVERBS_HANDLER(MLX5_IB_METHOD_PP_OBJ_ALLOC)` implements object allocation for `MLX5_IB_OBJECT_PP`.
- `struct mlx5_ib_pp` stores the mlx5 core device pointer and allocated rate-limit index for cleanup.
- `mlx5_rl_add_rate_raw()` creates the hardware/software rate-limit entry from the raw `set_pp_rate_limit_context` input.
- `mlx5_rl_remove_rate_raw()` removes the entry on uobject cleanup.
- The uverbs declarations define `MLX5_IB_METHOD_PP_OBJ_ALLOC`, `MLX5_IB_METHOD_PP_OBJ_DESTROY`, attributes for handle, raw context, flags, and output index, and the exported `mlx5_ib_qos_defs[]` UAPI definition chain.

## Control Flow

Userspace creates a packet-pacing object through the named uverbs allocation method. The handler obtains the calling mlx5 ucontext, rejects non-DEVX contexts by requiring `c->devx_uid`, allocates a `mlx5_ib_pp`, copies the raw rate-limit context from the uverbs attribute into a fixed-size stack buffer, and reads allocation flags.

The handler chooses the UID passed to `mlx5_rl_add_rate_raw()`: a dedicated index uses the caller's DEVX UID, while the shared-resource path uses `MLX5_SHARED_RESOURCE_UID`. On success it stores the core device pointer in the object, attaches the object to the uverbs IDR handle, finalizes creation, and copies the allocated index back to userspace.

Object destruction is handled by `pp_obj_cleanup()`. The cleanup callback retrieves the stored `mlx5_ib_pp`, removes the raw rate-limit entry by index, frees the object, and returns success. `mlx5_ib_qos_defs[]` publishes the object tree only when `pp_is_supported()` returns true.

## Dependencies

The file depends on RDMA named uverbs ioctl infrastructure, mlx5 user ioctl command IDs and verbs ABI definitions, mlx5 core driver QoS/rate-limit helpers, mlx5 capability macros, and the mlx5 IB ucontext and packet-pacing object structures.

## Integration Points

- The mlx5 IB UAPI definition array `mlx5_ib_qos_defs[]` is consumed by the provider's uverbs object registration path.
- DEVX ucontexts provide the UID used for dedicated packet-pacing indexes.
- The raw context passed by userspace uses the mlx5 `set_pp_rate_limit_context` command layout and is forwarded to mlx5 core rate-limit management.
- The uverbs IDR object lifecycle owns the mlx5 rate-limit entry lifetime through `UVERBS_TYPE_ALLOC_IDR(pp_obj_cleanup)`.

## Risks

- Allocation is intentionally limited to DEVX contexts; callers without `devx_uid` receive `-EINVAL`.
- The raw context is copied into a fixed-size stack buffer after uverbs validates an attribute size between 1 byte and the mlx5 context size. Changes to the command layout or attribute size must keep that bound correct.
- If `uverbs_copy_to()` of the allocated index fails after `uverbs_finalize_uobj_create()`, the object has already been finalized. The caller sees an error but cleanup relies on uverbs lifecycle handling of the finalized object.
- The dedicated-index flag changes UID ownership semantics. Incorrect flag parsing could allocate a shared entry when userspace expects DEVX-private ownership, or the reverse.
- Cleanup assumes `uobject->object` is a fully initialized `mlx5_ib_pp` with a valid index; allocation failures before assignment free the object locally instead.

## Test/Build Signals

- Build coverage requires named uverbs ioctl support, mlx5 user ABI headers, mlx5 capability macros, and mlx5 rate-limit core helpers.
- Capability tests should verify that the object is not exposed unless all three packet-pacing capability bits are set.
- Allocation tests should cover missing DEVX UID, malformed or unsupported flags, minimum and maximum raw context lengths, shared-resource allocation, dedicated-index allocation, allocation failure, and output-index copy failure.
- Lifecycle tests should validate that destroy calls `mlx5_rl_remove_rate_raw()` exactly once per successful allocation and that failed allocations do not leave rate-limit entries or heap objects behind.
