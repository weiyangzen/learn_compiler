# Research: sources/linux/drivers/gpu/drm/i915/selftests/i915_sw_fence.c

## Purpose
Mock selftests for the i915 software fence implementation, covering self-dependencies, DAG ordering, chained dependencies, cross-workqueue signaling, timer waits, and DMA fence interop.

## Important APIs/Data Structures
- `i915_sw_fence`: software fence object under test.
- `alloc_fence()`, `free_fence()`, `__test_self()`: local allocation and baseline validation helpers.
- Subtests: `test_self`, `test_dag`, `test_AB`, `test_ABC`, `test_AB_C`, `test_C_AB`, `test_chain`, `test_ipc`, `test_timer`, `test_dma_fence`.
- `task_ipc` and mock DMA fence ops support asynchronous and DMA-fence scenarios.

## Control Flow
Each subtest constructs a specific dependency topology, commits fences, and verifies pending counts, completion state, and wait behavior. Chain and DAG tests build larger dependency graphs. IPC uses workqueue execution to signal a fence from another task context. Timer and DMA-fence tests validate interaction with delayed completion and external fence callbacks. The entrypoint runs all cases with `i915_subtests()`.

## Dependencies
Uses Linux completions, delays, prime-number iteration, DMA fence primitives, workqueues, and the i915 software fence implementation included through the selftest environment.

## Integration Points
Registered as `fence` in `i915_mock_selftests.h`. Its behavior is foundational for request submission fences, breadcrumb smoke tests, and other i915 synchronization helpers.

## Risks
Dependency graph bugs can create hangs, premature completion, or reference leaks. Cross-context signaling must avoid races between waiters and callbacks. DMA fence interop depends on correct callback lifetime and lock handling.

## Test/Build Signals
Failures return negative errors from the subtest and usually print dependency or pending-count mismatches. Build failures indicate API drift in `i915_sw_fence` or DMA fence integration.
