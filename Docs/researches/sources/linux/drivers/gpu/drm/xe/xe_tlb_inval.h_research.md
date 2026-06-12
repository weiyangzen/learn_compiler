# Research: sources/linux/drivers/gpu/drm/xe/xe_tlb_inval.h

## Purpose
Declares the TLB invalidation frontend API and fence wait helper.

## Important APIs/Data Structures
The header exposes GT early init, reset, all/GGTT/VM/range invalidations, fence init/wait, done handler, idle check, tilemask submission, and batch wait functions.

## Control Flow
Callers initialize per-GT invalidation state, issue invalidations with stack or heap fences, wait or receive async completion, and notify the frontend when backend completion messages arrive.

## Dependencies
Includes Linux types and `xe_tlb_inval_types.h`; forward-declares GT, GuC, and VM structures.

## Integration Points
Used by VM, SVM, page-table, page-reclaim, GuC backend, and GT reset code.

## Risks
`xe_tlb_inval_fence_wait()` is non-interruptible and should not be used in contexts where blocking indefinitely is unacceptable without a timeout/reset path.

## Test/Build Signals
Compile all invalidation users and test both synchronous stack-fence waits and asynchronous heap-fence completions.
