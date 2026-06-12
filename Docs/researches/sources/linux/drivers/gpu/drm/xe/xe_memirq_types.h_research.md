# Research: sources/linux/drivers/gpu/drm/xe/xe_memirq_types.h

## Purpose
`xe_memirq_types.h` defines the memory layout offsets and state structure for Xe memory-based interrupts.

## Important APIs/Data Structures
The key offsets are `XE_MEMIRQ_STATUS_OFFSET(inst)` for ISR-style status, `XE_MEMIRQ_SOURCE_OFFSET(inst)` for IIR-style source, and `XE_MEMIRQ_ENABLE_OFFSET` for the interrupt enable mask. `struct xe_memirq` stores the backing BO, iosys maps for source/status/mask areas, and an enabled flag.

## Control Flow
`xe_memirq.c` allocates a BO, initializes maps at these offsets, writes the mask during reset/postinstall, and uses source/status maps to detect and clear pending events.

## Dependencies
The header includes Linux `iosys-map.h` and forward-declares `struct xe_bo`. It relies on size macros such as `SZ_4K`.

## Integration Points
`xe_lrc.c` and GuC setup use addresses derived from these offsets. `xe_irq.c` depends on the same layout when dispatching memory-based interrupt handlers.

## Risks
The offsets encode hardware ABI. Changing them requires matching changes in LRC programming, GuC self config, and interrupt dispatch. Instance-scaled offsets assume the BO is large enough for all possible engine instances.

## Test/Build Signals
Build-time alignment assertions in `xe_memirq.c` validate status and source layout. Runtime tests should verify that source/status pointers match the addresses programmed into LRC contexts.
