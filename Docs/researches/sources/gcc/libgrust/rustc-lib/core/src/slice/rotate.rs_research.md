# Research: sources/gcc/libgrust/rustc-lib/core/src/slice/rotate.rs

## Purpose

This file implements the internal in-place slice rotation engine used by public slice rotation APIs. It operates on raw pointers and chooses among several algorithms based on element count and element size.

## Important APIs and Data Structures

- `pub unsafe fn ptr_rotate<T>(mut left: usize, mut mid: *mut T, mut right: usize)`
- Internal scratch type:
  - `type BufType = [usize; 32]`
  - used to size a stack buffer for the small-side buffered algorithm
- No user-facing structs are defined; the algorithm works directly with counts and raw pointers.

## Control Flow

- Early exit cases:
  - zero-sized `T` returns immediately
  - `left == 0` or `right == 0` returns because there is nothing to rotate
- The main loop chooses among three algorithms:
  - Algorithm 1: cycle-based replacement
    - chosen when `left + right < 24` or `T` is large
    - starts from `mid - left`
    - walks positions modulo `left + right` by `right` steps
    - computes the `gcd` effect implicitly and runs additional rounds for skipped cycles
    - uses one temporary value and repeated `replace`/`write`
  - Algorithm 2: buffered move
    - chosen when `min(left, right)` fits in the stack buffer
    - copies the smaller side into temporary storage
    - memmoves the larger contiguous region with `ptr::copy`
    - copies buffered elements back into the vacated hole
  - Algorithm 3: swap-based reduction
    - chosen for large rotations where buffer strategy is not available
    - repeatedly swaps equal-sized chunks from one side against the other with `ptr::swap_nonoverlapping`
    - shrinks the problem until one of the earlier cases becomes applicable
- The outer `loop` keeps reducing `left`, `right`, and `mid` until one algorithm completes and returns.

## Dependencies

- `crate::cmp` for `min(left, right)`
- `crate::mem::{self, MaybeUninit}` for size checks and temporary aligned stack storage
- `crate::ptr` for `copy`, `copy_nonoverlapping`, `swap_nonoverlapping`, `read`, `write`, and `replace`

## Integration Points

- `slice/mod.rs` exposes `rotate_left` and `rotate_right`; both compute `mid` and call this function under a simple bounds assertion.
- The implementation is generic over `T`, so it serves all slice element types and must preserve correctness across ZSTs, trivially copyable types, and move-only types.
- This file is an internal algorithm module, not a public API surface, but its performance directly controls the public rotation methods.

## Risks

- The function is fully unsafe and relies on the caller to provide a valid writable range spanning `[mid - left, mid + right)`.
- Algorithm selection is performance-sensitive. Threshold changes can create regressions without changing semantics.
- The buffered algorithm depends on alignment guarantees created by `(BufType, [T; 0])`; this is deliberate but subtle.
- Cycle replacement and chunk swapping use intricate pointer math. Off-by-one errors or incorrect case transitions would lead to silent memory corruption.
- Large-element handling is intentionally biased toward Algorithm 1; that heuristic is an optimization choice that may not generalize evenly across targets.

## Test/Build Signals

- The file is heavily commented with worked examples and algorithm rationale, which is a strong maintenance signal for behavior that is otherwise hard to infer from code alone.
- `slice/mod.rs` documents `rotate_left` and `rotate_right` as linear-time operations and routes all public calls here, so functional and performance tests for slice rotation implicitly validate this file.
- The module carries `// ignore-tidy-undocumented-unsafe`, indicating many unsafe blocks are intentionally present and explained in surrounding comments rather than suppressed entirely.
