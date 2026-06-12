# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_lfstack.h

## Purpose
This header defines a lock-free stack used by sanitizer internals where nodes are never unmapped and ABA resistance is needed.

## Important APIs/Data Structures
- `template <typename T> struct LFStack`
- Public operations: `Clear`, `Empty`, `Push`, `Pop`
- Internal state: `atomic_uint64_t head_`
- ABA management constants: `kCounterBits`, `kPtrMask`, `kCounterMask`, `kCounterInc`

## Control Flow
- `Push` repeatedly loads the current packed head, links `p->next` to the current pointer, increments the counter bits, and CAS-publishes the new packed head
- `Pop` repeatedly loads the head, returns `nullptr` when empty, otherwise CAS-swaps in the next pointer while preserving the current counter field
- `Empty` masks off the counter bits to test the pointer portion only

## Dependencies
- `sanitizer_internal_defs.h`
- `sanitizer_common.h`
- `sanitizer_atomic.h`

## Integration Points
The stack is a reusable concurrency primitive for sanitizer allocators or free lists where lock avoidance matters and node lifetime is effectively process-long.

## Risks
- The file explicitly requires that pushed memory is never `munmap`ed; violating that would make the ABA mitigation insufficient.
- `T` must contain a `next` field with the expected type and alignment.

## Test/Build Signals
- The comment documents different ABA-counter widths on 32-bit versus 64-bit builds via `FIRST_32_SECOND_64`.
- The implementation uses only atomic CAS loops, making it sensitive to platform atomic correctness rather than external locking.
