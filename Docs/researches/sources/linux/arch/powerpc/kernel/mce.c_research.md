# Research: sources/linux/arch/powerpc/kernel/mce.c

## Purpose
Implements the generic PowerPC machine-check event pipeline above the CPU-specific decode layer. It records machine-check events in per-CPU buffers, queues recoverable and unrecoverable work to later contexts, exposes a notifier chain, formats diagnostic output, and handles some HMI debug-trigger cases.

## Important APIs/Data Structures
Key APIs are `save_mce_event`, `get_mce_event`, `release_mce_event`, `machine_check_queue_event`, `mce_common_process_ue`, `mce_run_irq_context_handlers`, `machine_check_print_event_info`, and `mce_init`. Main data structures are `struct machine_check_event`, `struct mce_error_info`, and the per-CPU `struct mce_info` referenced from each PACA. The file also defines `mce_notifier_list`, the UE work item `mce_ue_event_work`, and HMI debug-trigger state.

## Control Flow
CPU-specific early handlers decode an error and call `save_mce_event`, which fills the top per-CPU event slot, marks disposition, and optionally queues UE-specific follow-up or pending irq work. Consumers can retrieve the most recent event through `get_mce_event` or move it into the delayed logging queue through `machine_check_queue_event`. Later `mce_run_irq_context_handlers` checks the PACA pending flag, invokes platform log hooks, drains queued events through `machine_check_process_queued_event`, schedules UE work, and clears the flag. `machine_process_ue_event` runs in workqueue context, notifies listeners, and optionally calls `memory_failure()` for physical-address-tagged UEs.

## Dependencies
Depends on PACA state, notifier chains, irq work, workqueues, exception-table helpers, platform hooks in `ppc_md`, optional memory failure support, and low-level NMI/HMI entry macros. It also uses OF properties and PVR checks to decide how `HMER_DEBUG_TRIG` should be interpreted on POWER9 systems.

## Integration Points
This layer sits between CPU-family-specific handlers in `mce_power.c`, generic interrupt/NMI entry, and higher-level consumers such as platform logging, KVM, notifier users, and memory-failure recovery. It also integrates with PACA allocation because each CPU needs an `mce_info` buffer installed at boot.

## Risks
The code relies on bounded per-CPU queues and nesting counters, so deep or repeated machine checks can silently drop events once `MAX_MC_EVT` is exceeded. It also mixes real-mode capture with later deferred processing, which means inconsistent release ordering or PACA corruption can lose the original fault narrative. HMI debug-trigger handling is especially hardware-specific and can misclassify edge cases on partially described systems.

## Test/Build Signals
Build signals include optional `CONFIG_MEMORY_FAILURE` and NMI/HMI infrastructure. Runtime evidence includes printed `MCE:` diagnostics, pending irq work processing, notifier callbacks, and `memory_failure()` invocation for UE events with physical addresses. Regressions usually show up as missing machine-check logs, repeated unrecovered machine checks, or malformed severity/type reporting.
