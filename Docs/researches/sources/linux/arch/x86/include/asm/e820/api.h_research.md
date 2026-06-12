# Research: sources/linux/arch/x86/include/asm/e820/api.h

## Purpose
Declares the x86 E820 memory-map manipulation API used to query, mutate, sanitize, reserve, and publish firmware memory ranges.

## Important APIs/Data Structures
Key callable interfaces: `e820__mapped_raw_any`, `e820__mapped_any`, `e820__mapped_all`, `e820__range_add`, `e820__range_update`, `e820__range_remove`, `e820__range_update_table`, `e820__update_table`, `e820__update_table_print`, `e820__memblock_alloc_reserved`. Important types or enums: `e820_table`, `e820_type`. Notable macros/constants: `_ASM_E820_API_H`.

## Control Flow
Call flow starts with early map ingestion, continues through range add/update/remove helpers, and ends with memblock setup and resource reservation.

## Dependencies
Direct dependencies are `asm/e820/types.h`. These headers provide the types, config knobs, compiler barriers, or adjacent architecture facilities that this interface builds on.

## Integration Points
Integration happens through inlining or external implementation of the declared helpers. Any x86 code that needs firmware memory-map representation and editing includes this header and then calls or expands the exported names directly.

## Risks
Memory-map errors can reserve the wrong regions, expose firmware pages to general allocation, or drop crash/kernel-reserved areas.

## Test/Build Signals
Relevant signals are compile-time coupling to 1 include(s), 20 declared or inline API surface(s), 1 macro/constant definition(s), header size of about 55 line(s). In practice, confidence comes from successful architecture builds that include this header and from any subsystem tests that execute the exposed paths.
