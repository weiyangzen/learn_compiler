# Research: sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_process.h

## Purpose

This header declares the AMDGPU RAS process coordination API. It separates manager lifecycle/interrupt code from the delayed bad-page retirement and reset-synchronization implementation in `amdgpu_ras_process.c`.

## Important APIs/Data Structures

- Declares initialization and teardown: `amdgpu_ras_process_init()` and `amdgpu_ras_process_fini()`.
- Declares interrupt handlers for UMC, unexpected, and poison-consumption paths.
- Declares process boundary helpers `amdgpu_ras_process_begin()` and `amdgpu_ras_process_end()`.
- Declares reset hooks `amdgpu_ras_process_pre_reset()` and `amdgpu_ras_process_post_reset()`.
- Forward-declares `enum ras_ih_type`.

## Control Flow

- The RAS manager calls these functions during IP lifecycle, interrupt dispatch, and GPU reset transitions.
- Rascore system notifications indirectly call begin/end helpers to bracket event processing.

## Dependencies

- Depends on `struct amdgpu_device` and manager-defined interrupt data passed as `void *`.
- Implementation depends on rascore process APIs and AMDGPU reset state, but this header keeps those details out of callers.

## Integration Points

- Included by `amdgpu_ras_mgr.h` and manager implementation files.
- Provides the manager-to-process boundary for RAS event handling and bad-page retirement.

## Risks

- The `void *data` interrupt parameters require callers and implementation to agree on payload type.
- Missing begin/end calls around rascore processing can break reset wait behavior.

## Test/Build Signals

- Build signal: manager code compiles against these declarations without needing process internals.
- Runtime signal: reset hooks and interrupt handlers execute in the expected order and complete event processing.
