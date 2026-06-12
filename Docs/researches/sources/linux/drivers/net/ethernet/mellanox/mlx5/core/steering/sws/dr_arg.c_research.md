# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_arg.c

## Purpose
`dr_arg.c` manages header-modify argument objects for SWS pattern/argument modify-header offload. It pools firmware header-modify argument objects, slices each object into fixed-size chunks, writes argument data to hardware, and recycles chunks when actions are released.

## Important APIs and Data Structures
- `enum dr_arg_chunk_size` defines supported log chunk sizes for 1, 2, 3, or 4 units.
- `struct dr_arg_pool` owns one chunk size, a free list, a domain pointer, and a mutex.
- `struct mlx5dr_arg_mgr` holds per-size pools for a domain.
- Public APIs include `mlx5dr_arg_mgr_create()`, `mlx5dr_arg_mgr_destroy()`, `mlx5dr_arg_get_obj()`, `mlx5dr_arg_put_obj()`, and `mlx5dr_arg_get_obj_id()`.
- `struct mlx5dr_arg_obj` records object ID, offset, and chunk size.

## Control Flow
Manager creation first checks pattern/argument support, then creates pools for each chunk size. A pool allocation creates one firmware modify-header argument object at a supported object range, creates software chunk descriptors for all offsets in that object, and splices them to the free list. `mlx5dr_arg_get_obj()` chooses chunk size from the number of actions, pops a chunk, writes data with `mlx5dr_send_postsend_args()`, and returns it. Put returns the chunk to the corresponding pool free list. Destroy walks free objects and destroys the firmware object only for the first chunk in each range.

## Dependencies
- Includes `dr_types.h`.
- Uses command helpers `mlx5dr_cmd_create_modify_header_arg()` and `mlx5dr_cmd_destroy_modify_header_arg()`.
- Uses `mlx5dr_send_postsend_args()` to write argument data.
- Depends on domain capability fields `log_header_modify_argument_granularity`, `log_header_modify_argument_max_alloc`, and `support_modify_argument`.
- Uses Linux list and mutex primitives.

## Integration Points
- `dr_domain.c` creates and destroys the argument manager when pattern/argument modify-header support exists.
- `dr_action.c` retrieves argument objects for modify-header and decap actions that use pattern/argument mode.
- Debug dump code reports argument object IDs for actions using this path.

## Risks
- Destroy only sees objects on free lists; leaked or still-referenced argument objects will prevent firmware object destruction from being complete.
- The object ID returned to users is `obj_id + obj_offset`; callers must not treat base IDs and chunk IDs interchangeably.
- Pool allocation returns `-EAGAIN` for firmware allocation failure, but public `get_obj` collapses failures to `NULL`.
- Chunk sizing rejects more than 64 actions; callers must validate or handle `NULL`.

## Test and Build Signals
- Build should verify command prototypes and capability field names.
- Tests should allocate/put each supported chunk size, exhaust a pool to force another firmware object allocation, and verify write failure returns the chunk.
- Domain tests should cover unsupported pattern/argument capability returning no manager.
