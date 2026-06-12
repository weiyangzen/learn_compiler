# Research: sources/linux/drivers/infiniband/hw/mlx5/srq_cmd.c

## Purpose
`srq_cmd.c` implements firmware command wrappers and async event tracking for mlx5 SRQ-like objects. It supports legacy SRQ commands and ISSI-era split object types: XRC SRQ, RMP, and XRQ/tag-matching.

## Important APIs/Data Structures
- Public APIs: `mlx5_cmd_create_srq`, `mlx5_cmd_destroy_srq`, `mlx5_cmd_query_srq`, `mlx5_cmd_arm_srq`, `mlx5_cmd_get_srq`, `mlx5_init_srq_table`, and `mlx5_cleanup_srq_table`.
- Context helpers `set_wq`, `set_srqc`, `get_wq`, and `get_srqc` translate `struct mlx5_srq_attr` to and from firmware WQ/SRQC fields.
- Command-specific helpers implement create/destroy/arm/query for legacy SRQ, XRC SRQ, RMP, and XRQ.
- `dev->srq_table.array` is an xarray keyed by SRQ number and stores `struct mlx5_core_srq` pointers for event lookup.

## Control Flow
- `mlx5_cmd_create_srq` chooses the resource type from IB SRQ type (`MLX5_RES_SRQ`, `MLX5_RES_XSRQ`, or `MLX5_RES_XRQ`), dispatches through `create_srq_split`, initializes refcount/completion, and stores the SRQ in the xarray. If xarray insertion fails, firmware destruction is run.
- `create_srq_split` selects legacy commands when `issi` is disabled; otherwise XRC SRQs use XRC commands, tag-matching SRQs use XRQ commands, and basic SRQs use RMP commands.
- User-backed SRQs compute a compatible page size/page offset with `set_srq_page_size`, verify PAS sizing, and populate PAS entries from `umem`; kernel-backed SRQs copy the PAS array supplied by `srq.c`.
- Destroy marks the xarray slot with `XA_ZERO_ENTRY`, destroys the firmware object, restores the pointer if destruction fails, and removes the placeholder only if no new object reused the SRQ number.
- Query and arm dispatch by resource type and decode the relevant state and low-watermark fields into `mlx5_srq_attr`.
- Async events filter for SRQ catastrophic error and low-watermark events, look up the SRQ, bump the common refcount, call the SRQ event callback, and release the resource.

## Dependencies
- Uses mlx5 firmware command APIs/layouts for SRQ/XRC_SRQ/RMP/XRQ, xarray locking, refcount/completion, umem page quantization, PAS population, and local `srq.h`/`qp.h`.
- Relies on `mlx5_core_res_put` from QP resource code for shared resource release.

## Integration Points
- `srq.c` calls these APIs after preparing user/kernel memory and SRQ attributes.
- QP code binds QPs to SRQ numbers created here.
- Firmware async events from the mlx5 notifier chain are routed through `srq_event_notifier` to SRQ event handlers in `srq.c`.

## Risks
- Four object models share one public API; mistakes in resource-type dispatch can send an SRQ to the wrong firmware command family.
- PAS size calculation and page-offset quantization must match firmware layout, especially for user memory.
- The xarray placeholder sequence during destroy protects against SRQ number reuse races; simplifying it can remove newly created objects.
- Event handling assumes `srq->event` is initialized before events can arrive.
- In `get_wq`/`get_srqc`, signature flag extraction uses `in->flags &= MLX5_SRQ_FLAG_WQ_SIG`; any caller expecting preservation of other flags must account for that behavior.

## Test/Build Signals
- Build signals include valid command fields for all four SRQ object families and matching prototypes with `srq.h`.
- Runtime tests should cover create/query/arm/destroy for legacy SRQ mode and ISSI split mode, XRC SRQs, tag-matching XRQs, RMP-backed basic SRQs, SRQ event delivery, and destroy failure/retry behavior.
