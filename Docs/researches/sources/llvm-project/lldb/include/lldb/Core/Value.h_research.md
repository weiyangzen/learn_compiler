# Research: sources/llvm-project/lldb/include/lldb/Core/Value.h

## Purpose
Represents a typed debugger value as either scalar bytes, an address, or a load address, plus contextual metadata such as register, variable, type, or compiler type.

## Important APIs/Data Structures
`Value` has `ValueType` and `ContextType` enums, a `Scalar`, `DataBufferHeap`, `CompilerType`, context pointer, and address type. APIs include byte setting/appending, compiler type get/set, register/type/variable access, `Dump`, default-format selection, byte-size calculation, data extraction, and address-type conversion. `ValueList` stores multiple `Value` objects.

## Control Flow
Producers set a value type, context, and bytes/scalar data. Consumers ask for size/data/default format using an execution context when target information is needed.

## Dependencies
Uses `Scalar`, `DataBufferHeap`, `DataExtractor`, `CompilerType`, `RegisterInfo`, `ExecutionContext`, `Stream`, `Type`, `Variable`, and LLDB format/address enums.

## Integration Points
Expression variables, value objects, register display, and materialization code use `Value` as a common transport for typed data.

## Risks
The raw context pointer must match `ContextType`. Byte-size calculation can fail without target/compiler type data, and scalar versus buffer state must stay coherent.

## Test/Build Signals
Tests should cover scalar, file-address, load-address, register, variable, and compiler-type contexts plus `GetData` and default-format behavior.
