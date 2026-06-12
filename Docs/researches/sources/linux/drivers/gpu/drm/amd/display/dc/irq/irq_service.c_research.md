# Research: sources/linux/drivers/gpu/drm/amd/display/dc/irq/irq_service.c

## Purpose
- Implements the common DAL IRQ service helpers shared by DCE and DCN generation-specific interrupt services.
- Provides construction/destruction, source table lookup, generic enable/ack register programming, IV-source translation dispatch, and HPD-specific ack/polarity handling.

## Important APIs/Data Structures
- `dal_irq_service_construct()` attaches the `dc_context` from `struct irq_service_init_data`; generation constructors then fill `info` and `funcs`.
- `dal_irq_service_destroy()` frees the allocated service and NULLs the caller's pointer.
- `find_irq_source_info()` bounds-checks `enum dc_irq_source` before indexing `irq_service->info`.
- `dal_irq_service_set_generic()` and `dal_irq_service_ack_generic()` perform masked read/modify/write on enable and ack registers using `struct irq_source_info` fields.
- `dal_irq_service_set()`, `dal_irq_service_ack()`, and `dal_irq_service_to_irq_source()` are the common public behavioral paths used by higher-level interrupt code.
- `hpd0_ack()` and `hpd1_ack()` ack HPD interrupts and update interrupt polarity from delayed HPD sense status.

## Control Flow
- Generation-specific constructors allocate `struct irq_service`, call `dal_irq_service_construct()`, then set the source-info table and the `to_dal_irq_source` function pointer.
- Enabling a source first finds the table entry, acks any pending interrupt, then either invokes a source-specific set callback or writes the generic enable value.
- Acking a source similarly finds the table entry and either invokes a source-specific ack callback or writes the generic ack value.
- HPD ack reads status, performs the generic ack write, flips polarity in the control register so the next edge is captured, and writes the updated control value.

## Dependencies
- Depends on `dm_services.h` and `reg_helper.h` for register access and field extraction/update, `include/irq_service_interface.h` for public service APIs, `irq_service.h` for internal structs, and DCE/DCN generation headers for concrete constructors.
- Uses `kfree`, logging, `ASSERT`, and `BREAK_TO_DEBUGGER` from the surrounding AMD display kernel environment.

## Integration Points
- Sits between DRM/display interrupt dispatch and generation-specific register tables.
- Called by ASIC-specific IRQ services under `dc/irq/*` and by higher-level DC code that enables, disables, acknowledges, or translates interrupt sources.
- HPD polarity behavior directly affects link detection and hotplug event delivery.

## Risks
- `dal_irq_service_set()` acks before enabling/disabling, so incorrect table entries can clear an interrupt unexpectedly or write the wrong ack bit.
- Dummy set/ack callbacks deliberately warn and assert; seeing them at runtime means a caller attempted to use an unsupported source.
- HPD polarity masks are hardcoded in this file for HPD0/HPD1-style register layouts; mismatch with a generation's status/control definitions can cause missed hotplug edges.
- Null or invalid init data leaves a partially constructed service if callers ignore the debug break.

## Test/Build Signals
- Build coverage must include at least one DCE/DCN IRQ service user so the shared symbols are referenced.
- Runtime signals include successful enable/ack of vblank, pflip, HPD, and DMUB sources without dummy warnings or table lookup errors.
- Hotplug testing should verify both plug and unplug edges because HPD ack polarity flipping is central to this file.
