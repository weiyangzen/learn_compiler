# Research: sources/llvm-project/compiler-rt/lib/orc/executor_symbol_def.h

## Purpose

`executor_symbol_def.h` defines the runtime representation of a resolved JIT symbol: an executor address plus ORC symbol flags. It mirrors the JIT-side symbol flag contract closely enough for resolver and lookup callbacks.

## Important APIs and Data Structures

Key types are `JITSymbolFlags`, `JITSymbolFlags::FlagNames`, `ExecutorSymbolDef`, `SPSJITSymbolFlags`, and `SPSExecutorSymbolDef`. Accessors include `getRawFlagsValue`, `getTargetFlags`, `getAddress`, and `getFlags`.

## Control Flow

The JIT controller returns serialized symbol definitions to runtime callbacks such as lazy reentry resolution. The runtime deserializes the address and flags, checks or ignores flags depending on context, and converts the address to a callable pointer when needed.

## Dependencies

The header depends on `bitmask_enum.h` for flag operators, `executor_address.h` for address storage and serialization, and `simple_packed_serialization.h` for tuple-based SPS traits.

## Integration Points

`resolve.cpp` uses `SPSExpected<SPSExecutorSymbolDef>` to receive lazy-resolver results. Platform symbol lookups and MachO symbol tables use similar address/flag concepts when mediating controller lookups.

## Risks

Flag bit values must remain synchronized with the JIT-side `JITSymbolFlags`. Deserialization casts raw flag bytes without validation. Target-specific flags are only one byte here, so widening would be an ABI change.

## Test and Build Signals

Build signals are successful serialization of `ExecutorSymbolDef` and bitmask flag use. Runtime/test signals include resolver callbacks returning correct addresses and flags, and symbol-definition unit tests round-tripping address/flag pairs.
