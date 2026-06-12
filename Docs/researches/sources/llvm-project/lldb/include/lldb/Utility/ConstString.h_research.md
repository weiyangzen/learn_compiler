# Research: sources/llvm-project/lldb/include/lldb/Utility/ConstString.h

## Purpose

`ConstString.h` declares LLDB's uniqued string value type, enabling fast pointer equality for strings stored in a process-wide string pool.

## Important APIs and Data Structures

- `ConstString` stores a single `const char *` into the string pool.
- Constructors and setters accept C strings, string refs, fixed-length strings, and mangled/demangled counterpart pairs.
- APIs include `GetCString()`, `AsCString()`, `GetStringRef()`, `GetString()`, `GetLength()`, `Clear()`, `Equals()`, `Compare()`, `Dump()`, `DumpDebug()`, `IsEmpty()`, `IsNull()`, `GetMangledCounterpart()`, and `GetMemoryStats()`.
- LLVM integrations include `format_provider`, `DenseMapInfo`, and raw stream output.

## Control Flow

Setting a string interns it into the global pool and stores the pool pointer. Equality between two `ConstString` values is pointer comparison. Length is recovered from pool metadata. Optional mangled/demangled counterpart metadata avoids repeated demangling for known symbol names.

## Dependencies

The header depends on LLVM `StringRef`, `DenseMapInfo`, `format_variadic`, raw streams, LLDB `Stream`, and standard string/view types.

## Integration Points

ConstString is used widely for symbols, names, settings, type identifiers, trace data-kind keys, and dense-map keys where repeated string comparisons are common.

## Risks

Interned strings live for the life of the program, so unbounded unique input can grow memory. Null and empty strings are distinguishable in some APIs but not in plain `StringRef`, requiring careful comparisons. Non-ConstString comparisons are slower than pointer equality.

## Test/Build Signals

Signals include pointer equality for repeated strings, null versus empty behavior, fixed-length and trimmed-string interning, mangled counterpart lookup, DenseMap key behavior, and meaningful memory stats.
