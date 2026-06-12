# Research: sources/linux/drivers/hv/hv_proc.c

## Purpose
`hv_proc.c` provides Hyper-V processor and partition memory hypercall helpers used by root/L1 partition functionality. It deposits memory pages into partitions, retries processor creation after memory-shortage statuses, creates virtual processors, notifies that all processors have started, and probes logical processor existence.

## Important APIs/Data Structures
- `HV_DEPOSIT_MAX` defines how many GPA entries fit in one Hyper-V deposit-memory input page.
- `hv_call_deposit_pages()` allocates pages on a NUMA node, populates `struct hv_deposit_memory`, and issues `HVCALL_DEPOSIT_MEMORY`.
- `hv_deposit_memory_node()` chooses deposit size and target partition based on Hyper-V memory-related status codes.
- `hv_result_needs_memory()` classifies statuses that should trigger memory deposit/retry.
- `hv_call_add_logical_proc()` wraps `HVCALL_ADD_LOGICAL_PROCESSOR`.
- `hv_call_create_vp()` wraps `HVCALL_CREATE_VP`.
- `hv_call_notify_all_processors_started()` wraps `HVCALL_NOTIFY_PARTITION_EVENT`.
- `hv_lp_exists()` probes `HVCALL_GET_LOGICAL_PROCESSOR_RUN_TIME`.

## Control Flow
Page deposit validates the requested page count, allocates one temporary page for page pointers, allocates a counts array, then allocates the requested number of pages in the largest possible orders. It splits higher-order pages, disables interrupts, fills the per-CPU hypercall input page with partition ID and GPA list, issues a rep hypercall, restores interrupts, and either leaves deposited pages owned by the hypervisor or frees allocations on failure.

Logical processor and VP creation call their hypercalls in a retry loop. If the host returns a memory-shortage status, they deposit more pages with `hv_deposit_memory_node()` and retry until success or deposit failure. VP creation pre-deposits an empirically chosen 90 pages for non-current partitions.

`hv_lp_exists()` uses runtime query success or `HV_STATUS_INVALID_LP_INDEX` to answer existence; unexpected failures log and BUG.

## Dependencies
The file depends on per-CPU Hyper-V input/output pages from `hv_common.c`, NUMA allocation, page splitting/freeing, Hyper-V HDK structures, clockchip/CPU hotplug context, and status helpers from `hv_common.c`.

## Integration Points
Root partition or Microsoft Hypervisor management code calls these helpers while adding logical processors or virtual processors. They integrate with `hv_current_partition_id`, `hv_root_partition()`, `hv_numa_node_to_pxm_info()`, and Hyper-V status logging/conversion helpers.

## Risks
Interrupts must remain enabled during page allocation but disabled around per-CPU hypercall buffer use. Failure paths must free all split pages exactly once. Deposited pages become hypervisor-owned and must not be freed after a successful deposit. The fixed 90-page VP pre-deposit is empirical and may be host-sensitive. `hv_lp_exists()` intentionally crashes on unexpected statuses, which is appropriate only if those statuses indicate serious platform inconsistency.

## Test/Build Signals
Signals include successful root/L1 partition builds, logical processor add tests under low hypervisor memory, VP creation for child partitions, deposit-memory failure logging, correct freeing on induced failures, and `hv_lp_exists()` returning false for invalid LP indexes without triggering BUG.
