# Research: sources/linux/drivers/media/platform/qcom/venus/hfi_venus.h

## Purpose
`hfi_venus.h` exposes the public lifecycle interface for the Venus HFI transport backend. It lets core code create, destroy, and reinitialize the queue-based HFI device without exposing internal queue or register details.

## Important APIs/Data Structures
The header forward-declares `struct venus_core` and declares `venus_hfi_create(struct venus_core *core)`, `venus_hfi_destroy(struct venus_core *core)`, and `venus_hfi_queues_reinit(struct venus_core *core)`.

## Control Flow
There is no implementation in this header. The expected flow is create during core/HFI setup, queue reinit after resets or recovery that preserve allocated shared memory, and destroy during driver teardown.

## Dependencies
The only direct dependency is the Venus core type. The implementation depends on `hfi_venus.c` and installs backend operations into the core.

## Integration Points
`venus_hfi_create()` attaches the HFI backend to `core->ops` and `core->priv`. `venus_hfi_destroy()` reverses that setup. `venus_hfi_queues_reinit()` is an integration hook for reset/recovery paths that need fresh queue headers without reallocating the backend object.

## Risks
Because the header hides internal state, callers must respect lifecycle ordering: no session commands before create, no queue reinit after destroy, and no HFI callbacks after destroy. Misordered use would dereference cleared `core->priv` or stale queue memory.

## Test/Build Signals
Compilation validates that core/HFI setup code can see the transport lifecycle functions. Runtime signals include successful core creation, session commands reaching firmware, recovery paths restoring queue communication after reinit, and clean teardown without IRQ or DMA use-after-free.
