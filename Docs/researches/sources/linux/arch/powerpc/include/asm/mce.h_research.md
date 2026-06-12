# Research: sources/linux/arch/powerpc/include/asm/mce.h

## Purpose
Defines the machine-check event taxonomy and reporting interfaces for PowerPC, primarily Book3S 64-bit. It standardizes severity, initiator, error-type classification, event queue storage, and helper APIs for recording and processing machine-check exceptions.

## Important APIs/Data Structures
Important types are the enums `MCE_Version`, `MCE_Severity`, `MCE_Disposition`, `MCE_Initiator`, `MCE_ErrorType`, the subtype enums for UE/SLB/ERAT/TLB/user/RA/link errors, `struct machine_check_event`, `struct mce_error_info`, and `struct mce_info`. Key APIs include `save_mce_event()`, `get_mce_event()`, `release_mce_event()`, `machine_check_queue_event()`, `machine_check_print_event_info()`, notifier registration, and Book3S-64-only helpers such as `flush_and_reload_slb()` and `__machine_check_early_realmode_p*()`.

## Control Flow
The runtime flow is: machine-check handlers classify an error into `mce_error_info`, save or queue a `machine_check_event`, optionally notify listeners or schedule irq work, and later allow deferred consumers to fetch and release events. Config guards decide whether irq-context handlers and early real-mode recovery helpers exist.

## Dependencies
Dependencies include basic bitops, `pt_regs`, notifier infrastructure, and architecture-specific machine-check handlers elsewhere in the tree. The richer helper set only exists for `CONFIG_PPC_BOOK3S_64`.

## Integration Points
This header integrates the early machine-check trap path, deferred work queues, user-visible error reporting, notifier consumers, and KVM’s stored `mce_evt` field in `kvm_vcpu_arch`.

## Risks
Risk is high because event structures cross asynchronous boundaries. Misclassifying severity or address validity can mislead recovery policy, and the queue-count limits (`MAX_MC_EVT`) mean overflow or release bugs matter. The config split between inline stubs and real handlers also needs careful caller discipline.

## Test/Build Signals
Build signals should include Book3S 64-bit and non-Book3S 64-bit builds to verify stub behavior. Runtime validation should cover machine-check logging, notifier invocation, deferred irq work, and any early recovery path enabled by platform firmware/CPU generation.
