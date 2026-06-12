# Research: sources/linux/tools/perf/util/unwind.h

## Purpose
Defines the generic DWARF unwind API, unwind entries, callback type, and libunwind operation table with feature-gated fallbacks.

## Important APIs/Data Structures
- Primary symbols visible in this file: maps, perf_sample, thread, unwind_entry, map_symbol, unwind_libunwind_ops, map, int(), unwind__get_entries(), LIBUNWIND__ARCH_REG_ID(), unwind__prepare_access(), unwind__flush_access(), unwind__finish_access().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
Callers prepare access when maps change, ask unwind__get_entries for callchain frames, then flush or finish cached access as needed.

## Dependencies
- Direct includes observed in the file: <linux/compiler.h>, <linux/types.h>, "util/map_symbol.h".
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Used by thread, callchain, libdw, and libunwind implementations.

## Risks
Fallback inline no-ops can hide missing unwind support; callers must tolerate zero entries.

## Test/Build Signals
- Compile HAVE_DWARF_UNWIND_SUPPORT on/off and verify callchain behavior degrades predictably without unwind libraries.
- Review build matrix coverage because this file contains preprocessor-gated paths.
- Observed build gates or weak hooks: HAVE_DWARF_UNWIND_SUPPORT, HAVE_LIBUNWIND_SUPPORT.
