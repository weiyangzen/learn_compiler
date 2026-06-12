# Research: sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_nbio_v7_9.c

## Purpose

This file implements the AMDGPU NBIO v7.9 interrupt backend for rascore. It wires RAS controller and ATHUB error-event interrupt sources into AMDGPU IRQ registration and forwards received interrupts to the RAS manager.

## Important APIs/Data Structures

- `amdgpu_ras_nbio_sys_func_v7_9` exports `set_ras_controller_irq_state` and `set_ras_err_event_athub_irq_state`.
- `nbio_v7_9_ras_controller_irq_funcs` and `nbio_v7_9_ras_err_event_athub_irq_funcs` are `struct amdgpu_irq_src_funcs` callback tables.
- Static handlers include `nbio_v7_9_set_ras_controller_irq_state()`, `nbio_v7_9_process_ras_controller_irq()`, `nbio_v7_9_set_ras_err_event_athub_irq_state()`, and `nbio_v7_9_process_err_event_athub_irq()`.

## Control Flow

- Initialization functions assign IRQ source callback tables to `adev->nbio.ras_controller_irq` and `adev->nbio.ras_err_event_athub_irq`, register IRQ sources with `amdgpu_irq_add_id()`, and enable/disable IRQ state through `amdgpu_irq_get()` or `amdgpu_irq_put()`.
- Controller IRQ processing delegates to `amdgpu_ras_mgr_handle_controller_interrupt()`.
- ATHUB fatal/error-event processing delegates to `amdgpu_ras_mgr_handle_fatal_interrupt()`.

## Dependencies

- Depends on AMDGPU IRQ APIs, NBIO IRQ source storage, IV entries, and the RAS manager interrupt handlers.
- Depends on rascore's `struct ras_nbio_sys_func` contract.
- Uses NBIO v7.9-specific client/source IDs when registering IRQs.

## Integration Points

- `amdgpu_ras_mgr_init_nbio_config()` installs this backend for NBIO IP version 7.9.
- rascore hardware initialization calls the configured NBIO functions to arm or disarm RAS interrupts.
- Interrupt callbacks connect AMDGPU's IH path to unified RAS event processing.

## Risks

- IRQ source IDs and callback assignment must match NBIO v7.9 hardware; wrong IDs produce missing or misrouted RAS interrupts.
- Enabling/disabling IRQs through get/put must remain balanced across init/fini paths.
- The process callbacks pass raw interrupt data to manager handlers; handler assumptions must match the IRQ source.

## Test/Build Signals

- Build signal: compiles against AMDGPU IRQ and NBIO structures and links the exported sys-function table.
- Runtime signal: RAS controller and ATHUB interrupts register successfully and trigger manager handler logs.
- Failure signal: absent RAS interrupts, unbalanced IRQ state warnings, or handler `-EPERM` returns indicate registration/readiness problems.
