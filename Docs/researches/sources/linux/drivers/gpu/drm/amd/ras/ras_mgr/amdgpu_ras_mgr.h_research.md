# Research: sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_mgr.h

## Purpose

This header defines the AMDGPU RAS manager public interface and manager state. It is the main include point for AMDGPU code that needs to access unified RAS lifecycle, interrupt dispatch, command handling, reset coordination, and bad-page helper APIs.

## Important APIs/Data Structures

- `enum ras_ih_type` classifies interrupt sources as block-controller, consumer-client, fatal-error, or none.
- `struct ras_ih_info` carries a RAS block plus either a raw `amdgpu_iv_entry` or PASID/reset callback data.
- `struct amdgpu_ras_mgr` stores `adev`, `ras_core`, delayed bad-page retirement work, event manager, virtualization command state, last poison-consumption sequence number, readiness, pause state, and completion used for reset synchronization.
- Declares `ras_v1_0_ip_block` and public manager helpers such as `amdgpu_ras_mgr_dispatch_interrupt()`, `amdgpu_ras_mgr_handle_ras_cmd()`, `amdgpu_ras_mgr_pre_reset()`, and `amdgpu_ras_mgr_lookup_bad_pages_in_a_row()`.

## Control Flow

- Callers retrieve the manager with `amdgpu_ras_mgr_get_context()` and then use exported helpers that validate readiness in the `.c` implementation.
- Interrupt producers fill `ras_ih_info` and call the dispatch or specific handler entry points.
- Reset code calls pre/post reset helpers to pause RAS event processing around GPU reset.

## Dependencies

- Includes `ras.h` for rascore types and `amdgpu_ras_process.h` for process coordination declarations.
- Depends on AMDGPU types such as `struct amdgpu_device`, `struct amdgpu_iv_entry`, and `pasid_notify`.
- The manager struct embeds kernel `delayed_work` and `completion` objects.

## Integration Points

- Included by manager implementation files, RAS interrupt handlers, command front ends, and reset paths.
- Connects AMDGPU-specific event/interrupt data to rascore's generic RAS event model.
- Provides the manager pointer stored under the existing AMDGPU PSP RAS context.

## Risks

- `struct amdgpu_ras_mgr` is shared across several source files; layout changes can affect workqueue, VF, process, and event code at once.
- `ras_ih_info` uses a union, so handlers must interpret fields according to the interrupt source path.
- Public helpers generally require a fully initialized manager; direct callers must handle `-EPERM`, `-EINVAL`, or false results.

## Test/Build Signals

- Build signal: AMDGPU RAS manager, process, command, and interrupt files compile against this shared interface.
- Runtime signal: interrupt dispatch and reset hooks can access a stable `ras_core` and event completion state.
- Failure signal: null manager context or invalid union interpretation typically appears as dropped interrupts or reset synchronization warnings.
