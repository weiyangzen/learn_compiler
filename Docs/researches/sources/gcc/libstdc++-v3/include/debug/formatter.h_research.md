# Research: sources/gcc/libstdc++-v3/include/debug/formatter.h

## Purpose
This header implements the diagnostic formatting backbone for libstdc++ debug mode. It captures iterator, sequence, integer, predicate, and type information and turns failed debug checks into rich error reports.

## Important APIs/Data Structures
Key structures are the `_Debug_msg_id` enum, which enumerates the failure kinds, and `__gnu_debug::_Error_formatter`, which stores the failure site and an array of typed `_Parameter` records. `_Parameter` uses a tagged union to represent iterators, sequences, integers, strings, instances, and iterator value types. The header also declares optional backtrace hooks when `_GLIBCXX_HAVE_STACKTRACE` is set and uses `_GLIBCXX_TYPEID` to abstract over RTTI availability.

## Control Flow
The file first configures optional backtrace support and RTTI helpers, then forward-declares iterator wrapper types needed for formatting. Inside `__gnu_debug`, `_Error_formatter` constructors analyze iterator kinds, constantness, and state such as singular, begin, end, reverse-begin, or before-begin. The rest of the class builds a fluent interface that the debug macros use to attach contextual parameters before `_M_error()` emits the final diagnostic.

## Dependencies
Its direct dependency is `<bits/c++config.h>`, plus optional `<typeinfo>`. It also depends conceptually on safe-iterator types and, when enabled, the external backtrace support functions.

## Integration Points
`debug/macros.h` builds `_Error_formatter` instances at each failed check site, and the safe-iterator/safe-sequence infrastructure supplies the state that formatter serializes. This header is therefore the diagnostic sink for the whole debug subsystem.

## Risks
The formatter is sensitive to ABI details, RTTI availability, and optional stacktrace support. Because it snapshots lots of type and iterator state, mismatches between safe-iterator invariants and formatter expectations can produce misleading diagnostics. Its internal unions and conditional constructors also make it a maintenance-heavy header.

## Test/Build Signals
Strong signals are debug-mode tests that intentionally trigger failures and verify the reported message kind, source location, iterator state, and optional backtrace behavior. Builds with and without RTTI or stacktrace support should both be covered.
