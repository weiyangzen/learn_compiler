# Research: sources/linux/include/trace/events/mmflags.h

## Purpose
`mmflags.h` provides shared trace formatting helpers for MM flags rather than defining a standalone trace system.

## Important APIs/data structures
- This helper header intentionally does not define `TRACE_SYSTEM`.
- Trace events: No direct `TRACE_EVENT()` instances; this header exports shared trace formatting macros.
- Event classes/templates: No reusable event class is declared; events are defined directly.
- Defines `TRACE_GFP_FLAGS`, `show_gfp_flags()`, page flag string tables, compaction status/zone helpers, and conditional flag mappings based on kernel config.

## Control flow
Including trace headers expand these macros to register enum values and print allocation/page/compaction flags consistently in `TP_printk()` output.

## Dependencies
- Direct includes: `linux/node.h`, `linux/mmzone.h`, `linux/compaction.h`
- Includes `linux/node.h`, `linux/mmzone.h`, and `linux/compaction.h`; depends on config symbols such as `CONFIG_KASAN_HW_TAGS`, `CONFIG_LOCKDEP`, `CONFIG_MEMORY_FAILURE`, and others.

## Integration points
Consumed by MM trace headers such as `kmem.h` so GFP, page, migratetype, zone, and compaction fields are human-readable in trace output.

## Risks
Ordering of GFP masks is explicitly important because `__print_flags()` matches earlier composite masks first; adding flags in the wrong order changes rendered output.

## Test/build signals
Build signal is successful compilation of trace headers that include it; runtime signal is readable flag strings like `GFP_KERNEL` or page flag names in dependent MM traces.
