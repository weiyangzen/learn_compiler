# Research: sources/linux/arch/s390/include/asm/mmu_context.h

## Purpose
Implements the s390 address-space lifecycle hooks used by the generic MM core: context creation, MM switching, post-lock register programming, and activation.

## Important APIs/data structures
Key functions are `init_new_context()`, `switch_mm_irqs_off()`, `switch_mm()`, `finish_arch_post_lock_switch()`, and `activate_mm()`. The logic operates on `mm->context` fields defined in `asm/mmu.h`.

## Control flow
`init_new_context()` initializes locks/cpumasks, selects a region-table depth from `asce_limit`, creates the ASCE, and seeds the top-level table with the correct empty entry. `switch_mm_irqs_off()` updates lowcore user ASCE state and CPU attachment masks, while `finish_arch_post_lock_switch()` waits out pending flushes and finally loads CR1/CR7 according to the thread’s ASCE-primary mode.

## Dependencies
Depends on page-table allocation helpers, TLB flush helpers, control-register accessors, ASCE constants, and lowcore state.

## Integration points
This file is the direct bridge between the generic scheduler/MM core and s390 control-register/ASCE programming. It also intersects with KVM/gmap through `allow_cow_sharing` initialization and protected MM behavior.

## Risks
The order of cpumask updates, flush waits, and control-register loads is subtle. A wrong transition here can expose stale translations, attach CPUs to the wrong MM, or race with lazy TLB flushing. The multiple address-space depths also make `asce_limit` handling sensitive.

## Test/build signals
Signals come from stable process context switches, fork/exec behavior across 3/4/5-level address spaces, and correct TLB behavior under load. Bugs often manifest as sporadic address faults rather than clean failures.
