# Research: sources/linux/include/linux/smp_types.h

## Purpose
This header defines shared low-level flag values and node layout for call-single-data queues and related irq-work wakeup items used by SMP cross-CPU execution.

## Important APIs/Data Structures
The key constants are `CSD_FLAG_LOCK`, `IRQ_WORK_PENDING`, `IRQ_WORK_BUSY`, `IRQ_WORK_LAZY`, `IRQ_WORK_HARD_IRQ`, `IRQ_WORK_CLAIMED`, CSD type tags (`CSD_TYPE_ASYNC`, `CSD_TYPE_SYNC`, `CSD_TYPE_IRQ_WORK`, `CSD_TYPE_TTWU`), and `CSD_FLAG_TYPE_MASK`. The key structure is `struct __call_single_node`, containing an `llist_node`, a flags union (`u_flags` or `a_flags`), and optional `src`/`dst` CPU fields on 64-bit builds.

## Control Flow
The structure is enqueued on per-CPU lockless call queues. Queue flushing first reads the type bits from `u_flags`, then interprets the containing object as a synchronous/asynchronous call-single-data item, irq-work item, or try-to-wake-up item. Atomic flags are used for irq-work state, while ordinary unsigned flags are used for CSD-style entries.

## Dependencies
It depends on `linux/llist.h`, atomic flag storage, and layout compatibility with users described in `smp.c` and irq-work code. `smp.h` embeds this node in `struct __call_single_data`.

## Integration Points
SMP call-function queues, irq-work, and scheduler wakeup paths share this node format so a single flush path can dispatch different queued work types. Debug builds may also use the optional source/destination CPU fields to diagnose stuck or misrouted calls.

## Risks
The dispatch logic relies on stable flag values and compatible leading layout across different work-item structs. Changing type bits, mask values, or field order can break queue decoding. Mixing atomic and non-atomic flag access incorrectly can race with irq-work claim/busy transitions.

## Test/Build Signals
Build with SMP, irq-work, scheduler wakeup, and 32-bit/64-bit configurations. Runtime signals include successful cross-CPU calls, irq-work execution, wakeup IPI paths, and no CSD lockup or type-dispatch warnings.
