# Research: sources/linux/drivers/gpu/drm/i915/selftests/igt_spinner.c

## Purpose
Implements a reusable GPU spinner batch for live selftests that need a request to become active and remain active until explicitly stopped.

## Important APIs/Data Structures
- `struct igt_spinner`: owns a hardware-status object, spinner batch object, VMAs, mapped batch pointer, sequence storage, and GT/context association.
- APIs: `igt_spinner_init()`, `igt_spinner_pin()`, `igt_spinner_create_request()`, `igt_spinner_end()`, `igt_spinner_fini()`, `igt_wait_for_spinner()`.
- Helper logic emits `MI_STORE_DWORD_IMM`, arbitration commands, recursive `MI_BATCH_BUFFER_START`, and final `MI_BATCH_BUFFER_END`.

## Control Flow
Initialization allocates internal GEM objects. Pinning maps and pins the HWS and batch into a context VM. Request creation writes a batch that stores the request seqno to HWS, executes the caller-supplied arbitration command, loops back to the batch start, and emits it through the engine. `igt_wait_for_spinner()` waits until the HWS seqno proves execution reached the spinner. Ending overwrites the batch start with `MI_BATCH_BUFFER_END` and flushes the chipset so the loop exits.

## Dependencies
Depends on GEM internal objects, VMA pinning, selftest GEM active helpers, GPU command definitions, `intel_context`, request creation, engine batch emission, chipset flushing, and wait utilities.

## Integration Points
Used by request cancellation, reset, preemption, and scheduling tests that need deterministic active GPU work.

## Risks
The generated batch is hardware-generation sensitive. Incorrect cache flushes or HWS address computation can make waiters time out. Reusing one spinner with multiple contexts is rejected; cleanup must unpin and unmap both objects.

## Test/Build Signals
Runtime failures appear as spinner start timeouts or request creation errors in callers. Build failures indicate command emission, VMA, or request API drift.
