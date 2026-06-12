# Research: sources/llvm-project/lldb/include/lldb/Utility/Flags.h

## Purpose
`Flags` is a small utility wrapper around a 32-bit bitmask. It gives LLDB code readable operations for setting, clearing, resetting, and testing flag bits.

## Important APIs/Data Structures
`lldb_private::Flags` stores a `uint32_t m_flags` via `ValueType`. It exposes `Get`, `GetBitSize`, `Reset`, bitwise modification helpers, and query helpers such as `AllSet`, `AnySet`, `Test`, `AllClear`, `AnyClear`, and `IsClear`.

## Control Flow
Callers initialize the wrapper with an optional mask, mutate it with set/clear/reset style operations, and query masks or single bits. All operations are inline and deterministic bitwise expressions.

## Dependencies
The header depends only on standard cstddef and cstdint.

## Integration Points
`Flags` is used by `Stream` for dump/output flags and by `Log` for log options. It also serves as a general LLDB utility for APIs that need compact bitmask state without exposing raw operations everywhere.

## Risks
The class has no thread synchronization and only supports 32-bit masks. Callers must choose non-overlapping bit values and avoid treating a mask as a single-bit argument where the API expects one. `Test` and `IsClear` use bitwise semantics, so zero masks can be misleading.

## Test/Build Signals
Basic tests should validate all set/clear predicates, reset behavior, and edge masks such as zero and all bits. Build signals are limited but widespread because dependent headers include it inline.
