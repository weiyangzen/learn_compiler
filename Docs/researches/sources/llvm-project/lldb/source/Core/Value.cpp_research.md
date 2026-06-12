# Research: sources/llvm-project/lldb/source/Core/Value.cpp

## Purpose

`Value.cpp` implements LLDB's low-level `Value` container and `ValueList`. A `Value` can represent a scalar, file address, load address, or host address, carry context such as register/type/variable, materialize bytes into `DataExtractor`, resolve memory-backed values into scalars, and convert file addresses to load addresses.

## Important APIs and Data Structures

- `Value` stores a `Scalar`, optional `CompilerType`, raw context pointer, `ValueType`, `ContextType`, and owned `DataBufferHeap`.
- `ValueType` distinguishes invalid, scalar, file address, load address, and host address.
- `ContextType` distinguishes invalid, `RegisterInfo *`, `Type *`, and `Variable *`.
- Byte/data APIs include `SetBytes()`, `AppendBytes()`, `AppendDataToHostBuffer()`, `ResizeData()`, `GetData()`, and `GetValueAsData()`.
- Type/context APIs include `GetCompilerType()`, `SetCompilerType()`, `GetValueByteSize()`, `GetValueDefaultFormat()`, `GetRegisterInfo()`, `GetType()`, and `GetVariable()`.
- `ValueList` is a simple vector wrapper for `Value` objects.

## Control Flow

Copy construction and assignment preserve owned host-buffer semantics: if the scalar points at the source object's buffer, bytes are copied and the scalar is repointed at the destination buffer. `GetCompilerType()` lazily derives a type from the context when possible. `GetValueAsData()` branches by `ValueType`: scalars are serialized directly, load addresses read from live process or target-loaded sections, file addresses resolve through a module/object file to load or section-offset addresses, and host addresses copy bytes from this process.

`ResolveValue()` uses `GetValueAsData()` plus `CompilerType::GetValueAsScalar()` to turn address-backed values into scalars. `ConvertToLoadAddress()` resolves a file address through a module into a target load address and updates the scalar/type on success.

## Dependencies

The implementation depends on `Address`, `Module`, `ObjectFile`, `CompilerType`, `Type`, `Variable`, `SymbolContext`, `ExecutionContext`, `Process`, `Target`, `SectionLoadList`, `DataExtractor`, `DataBufferHeap`, endian utilities, process state helpers, and LLDB logging/status classes.

## Integration Points

Expression evaluation, variable display, register display, value-object construction, and memory reads rely on this class to normalize values and bytes. It bridges static object-file addresses, target load addresses, host buffers, and compiler type systems.

## Risks

`Value` stores raw context pointers, so lifetime is managed externally. Host-address reads use direct `memcpy` and only guard null, so invalid host pointers can crash. File-address resolution requires module context and can fail for ambiguous or unloaded modules. Endianness differs for registers, target memory, object files, and host buffers. Error handling often clears or converts values to scalar on read failures, which can hide original address information.

## Test/Build Signals

Build signals include Core, expression, target, and value-object code compiling. Runtime signals include scalar serialization, register byte sizes/formats, variable type resolution, file/load/host memory reads, zero-sized type handling, module-based file-address conversion, live and target-loaded-section reads, and copied host-buffer ownership.
