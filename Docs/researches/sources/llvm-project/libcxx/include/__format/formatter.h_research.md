# Research: sources/llvm-project/libcxx/include/__format/formatter.h

## Purpose
This header provides the primary `std::formatter` template and the disabled formatter base used for unsupported types. It is the root customization point for all standard and user-defined formatters.

## Important APIs/Data Structures
- `__disabled_formatter` deletes construction, copy, and assignment to model disabled formatter specializations.
- `formatter<T, CharT>` inherits from `__disabled_formatter` by default.
- C++23 `enable_nonlocking_formatter_optimization<T>` defaults to false.
- `__set_debug_format(formatter)` calls `set_debug_format` when the formatter provides it.

## Control Flow
There is no formatting runtime path in the primary template. Unsupported types fail formatter requirements because the default specialization is not constructible or assignable. Tuple/range formatters can call `__set_debug_format` to request debug formatting from element formatters that support it.

## Dependencies
The header depends only on libc++ config and format forward declarations. Concrete formatter headers specialize `formatter` for supported types.

## Integration Points
Every formatter specialization in this group extends or specializes this template. `format_arg_store` uses formatter formattability concepts to decide whether a type becomes a handle or is rejected.

## Risks
The disabled base encodes standard-observable type traits; relaxing it would make unsupported types appear formattable. The nonlocking optimization variable is a C++23 extension point that must be specialized only when safe.

## Test/Build Signals
Tests should verify unsupported `formatter<T, CharT>` is disabled, supported specializations are constructible, C++23 nonlocking flags are present, and `__set_debug_format` has no effect for formatters without `set_debug_format`.
