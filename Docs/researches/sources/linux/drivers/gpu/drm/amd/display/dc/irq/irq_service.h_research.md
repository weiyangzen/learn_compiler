# Research: sources/linux/drivers/gpu/drm/amd/display/dc/irq/irq_service.h

## Purpose
- Defines the internal data model for DAL IRQ services and declares shared helpers used by DCE/DCN generation-specific implementations.
- Separates generic IRQ programming mechanics from per-ASIC source tables and IV-source mapping functions.

## Important APIs/Data Structures
- `struct irq_source_info_funcs` provides optional `set` and `ack` callbacks for sources that cannot use generic register programming.
- `struct irq_source_info` stores source/context IDs, enable register/mask/value pairs, ack register/mask/value, an optional status register, and callback hooks.
- `struct irq_service_funcs` contains the generation-specific `to_dal_irq_source()` mapper.
- `struct irq_service` stores the `dc_context`, the IRQ source table, and the service function table.
- Declarations for `dal_irq_service_construct()`, generic set/ack helpers, and `hpd0_ack()`/`hpd1_ack()` are consumed by the generation-specific C files.

## Control Flow
- The header itself has no executable flow; it defines how generation constructors populate an IRQ service and how the common implementation reads that populated state.
- Common code in `irq_service.c` uses these structures to locate source metadata, select generic versus callback behavior, and dispatch hardware source translation.

## Dependencies
- Includes `include/irq_service_interface.h` for public-facing IRQ service declarations and `irq_types.h` for the source enum and related types.
- Depends on `struct dc_context` and `struct irq_service_init_data` definitions supplied by the wider AMD display stack through included headers.

## Integration Points
- Included by every listed DCN IRQ service header/C file and by the common IRQ service implementation.
- The `irq_source_info` layout is the ABI between register-table macros in generation files and the common enable/ack logic.

## Risks
- Field ordering and semantics are assumed by many macro initializers; changing the structure requires auditing all generation tables.
- The enum-indexed `info` array contract depends on `irq_types.h` ordering and `DAL_IRQ_SOURCES_NUMBER`.
- Callback pointers are optional; an accidental NULL on a source needing custom handling makes the generic path touch registers directly.

## Test/Build Signals
- Compile errors in generation-specific IRQ service files quickly reveal struct or prototype drift.
- Runtime dummy warnings, table lookup failures, or incorrect HPD/pflip behavior can indicate mismatched `irq_source_info` initialization.
