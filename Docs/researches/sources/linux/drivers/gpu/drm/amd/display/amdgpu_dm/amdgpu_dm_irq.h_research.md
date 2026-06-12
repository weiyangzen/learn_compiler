# Research: sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_irq.h

## Purpose

`amdgpu_dm_irq.h` declares the public Display Manager IRQ interface used by AMDGPU DM and DC-adjacent code. It describes initialization, teardown, handler registration, handler unregistration, IRQ source hook setup, HPD/outbox initialization, and suspend/resume IRQ control.

## Important APIs/Data Structures

- `amdgpu_dm_irq_init(struct amdgpu_device *adev)` initializes DM IRQ handler tables.
- `amdgpu_dm_irq_fini(struct amdgpu_device *adev)` flushes and frees DM IRQ handlers.
- `amdgpu_dm_irq_register_interrupt(...)` registers a DC interrupt handler for high or low context.
- `amdgpu_dm_irq_unregister_interrupt(...)` unregisters a previously registered handler for a DC IRQ source.
- `amdgpu_dm_set_irq_funcs()` installs DM IRQ source functions in AMDGPU IRQ objects.
- `amdgpu_dm_outbox_init()` enables DMUB outbox interrupt handling.
- `amdgpu_dm_hpd_init()` and `amdgpu_dm_hpd_fini()` manage HPD interrupt setup.
- `amdgpu_dm_irq_suspend()`, `amdgpu_dm_irq_resume_early()`, and `amdgpu_dm_irq_resume_late()` control display interrupts across power transitions.

The header includes `irq_types.h` for DAL/DC IRQ definitions and relies on AMDGPU device declarations from consumers.

## Control Flow

This header contains documentation comments but no executable logic. The expected lifecycle is initialize once during DM startup, register handlers as DC components request them, install AMDGPU IRQ funcs, manage HPD/outbox interrupt enables, suspend/resume as the device changes power state, and finalize once during teardown.

## Dependencies

The API depends on `struct amdgpu_device`, `struct dc_interrupt_params`, and `enum dc_irq_source`. It also depends on the DC interrupt-context model because registration behavior differs between high IRQ context and low workqueue context.

## Integration Points

- DM initialization and destruction call init/fini.
- DC interrupt registration code calls register/unregister.
- AMDGPU IRQ setup calls `amdgpu_dm_set_irq_funcs()`.
- HPD management and DMUB outbox setup use the dedicated init/fini helpers.
- Suspend/resume sequencing uses the early and late resume split to restore HPDRX and HPD at different times.

## Risks

- Documentation states `amdgpu_dm_irq_register_interrupt()` returns an IRQ handler index and unregistration takes that index; implementation details should stay aligned with that contract.
- The API allows registration only outside interrupt handlers, which matters because low-context setup allocates memory and initializes work.
- Callers must pass valid DC IRQ sources and retain unregister tokens correctly.

## Test/Build Signals

- Compile signal is consistency between declarations and `amdgpu_dm_irq.c`.
- Runtime signal includes successful display interrupt registration, HPD interrupt operation, and clean teardown without pending low-context work.
