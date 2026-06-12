# Research: sources/linux/drivers/infiniband/hw/mlx5/qpc.c

## Purpose
`qpc.c` provides the low-level mlx5 command and tracking layer for QPs, DCTs, RQs, SQs, XRCDs, delay-drop settings, and async work-queue events. It is the resource registry beneath the higher-level verbs implementation in `qp.c`.

## Important APIs/Data Structures
- `struct mlx5_qp_table` from `qp.h` is initialized here with a radix tree for QP/RQ/SQ resources, an xarray for DCTs, a spinlock, and an mlx5 notifier block.
- Resource lifetime helpers include `create_resource_common`, `modify_resource_common_state`, `destroy_resource_common`, `mlx5_get_rsc`, `mlx5_core_put_rsc`, `mlx5_core_res_hold`, and `mlx5_core_res_put`.
- Public command wrappers include `mlx5_qpc_create_qp`, `mlx5_core_destroy_qp`, `mlx5_core_qp_modify`, `mlx5_core_qp_query`, `mlx5_core_create_dct`, `mlx5_core_destroy_dct`, `mlx5_core_dct_query`, `mlx5_core_create_rq_tracked`, `mlx5_core_destroy_rq_tracked`, `mlx5_core_create_sq_tracked`, and `mlx5_core_destroy_sq_tracked`.
- `struct mbox_info` abstracts per-opcode modify-QP input/output mailbox allocation.

## Control Flow
- Initialization sets up the radix tree/xarray, initializes debugfs for non-SMI devices, installs `rsc_event_notifier`, and registers with the mlx5 notifier chain.
- Event handling filters supported event types, extracts the firmware resource number, looks up the resource in the radix tree or DCT xarray, validates event type against resource type, and calls the resource event callback. The callback owns the final resource put for QP/RQ/SQ paths.
- Normal QP creation executes `CREATE_QP`, records `uid` and `qpn`, inserts the object into the radix tree, and adds debug tracking. Failure after firmware creation destroys the firmware QP.
- DCT creation executes `CREATE_DCT` and stores the object in `dct_xa`; DCT destruction drains first, waits for a drained completion, marks the xarray slot with `XA_ZERO_ENTRY`, destroys firmware state, then removes the placeholder only if no new DCT reused the same number.
- RQ/SQ tracked creation creates the firmware object then registers it in the shared radix tree. RQ destroy marks the resource invalid before firmware destroy so repeated destroy attempts can recover if firmware destruction fails.
- `mlx5_core_qp_modify` builds opcode-specific mailboxes for all supported QP transitions, executes the command, and optionally extracts ECE response bits.

## Dependencies
- Uses mlx5 core command execution APIs, notifier registration, debugfs QP helpers, radix tree and xarray infrastructure, refcount/completion primitives, and command layout macros.
- Uses `qp.h` for public interfaces and `mlx5_ib.h` for device/resource definitions.

## Integration Points
- `qp.c` is the main consumer for QP/DCT/RQ/SQ commands, modify transitions, delay-drop, XRCD allocation, and resource holds.
- `srq_cmd.c` uses `mlx5_core_res_put` for SRQ event resource release symmetry.
- Async hardware events from the mlx5 core notifier chain enter this file and are forwarded to callbacks installed by QP/WQ creation paths.

## Risks
- Resource references are deliberately transferred to event callbacks; a missing put in a callback leaks, while an extra put can complete/free too early.
- `XA_ZERO_ENTRY` placeholders prevent stale delete races during DCT destruction; altering that sequence risks deleting a newly created DCT with a reused number.
- Modify mailbox construction must match firmware command layouts exactly for each transition opcode.
- RQ invalid marking is specific to retryable destroy; changing this may expose stale resources to async events or prevent retry after failed firmware destroy.

## Test/Build Signals
- Build signals include valid command field names for all QP transition structures and no missing prototypes against `qp.h`.
- Runtime signals include event callbacks firing for PATH_MIG/COMM_EST/SQ_DRAINED/SRQ_LAST_WQE/WQ errors, DCT drain completions, clean QP debugfs add/remove, and no hangs waiting on resource completion during destroy.
- Hardware tests should cover QP create/modify/destroy, tracked RQ/SQ raw packet resources, DCT creation/destruction under event delivery, and forced firmware command failure unwind paths.
