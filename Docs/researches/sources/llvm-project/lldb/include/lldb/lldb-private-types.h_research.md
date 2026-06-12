# Research: sources/llvm-project/lldb/include/lldb/lldb-private-types.h

## Purpose
`lldb-private-types.h` collects internal LLDB typedefs and small data structures that are shared across private subsystems, especially register metadata, option validation, source-language representation, plugin loading, and debugger callbacks.

## Important APIs/Data Structures
`PathSmallString` is a 256-byte LLVM small string for paths. `LoadPluginCallbackType` describes dynamic plugin loading. `RegisterInfo` captures register name, alternate name, byte size/offset, encoding, display format, register-kind numbers, value/invalidation dependencies, and optional `RegisterFlags`; its `data` and `mutable_data` helpers slice register context bytes. `RegisterSet` groups register indices. `SourceLanguage` type-erases a DWARF source language name/version and converts to LLDB language metadata. `OptionEnumValueElement`, `OptionEnumValues`, `OptionValidator`, `type128`, `type256`, `ValueObjectProviderTy`, `DebuggerDestroyCallback`, and `CommandOverrideCallbackWithResult` are supporting contracts.

## Control Flow
Most content is declarative. Inline helpers in `RegisterInfo` return `ArrayRef` views based on `byte_offset` and `byte_size`; `SourceLanguage` declares conversion and query methods implemented elsewhere.

## Dependencies
It includes `lldb-types.h`, `llvm/ADT/ArrayRef.h`, `llvm/ADT/SmallString.h`, and `<type_traits>`, and forward-declares `llvm::sys::DynamicLibrary`, `Platform`, `ExecutionContext`, and `RegisterFlags`.

## Integration Points
Register contexts, architecture plugins, command option tables, expression materialization, and debugger lifecycle hooks use these types. `static_assert(std::is_trivial<RegisterInfo>)` protects table-style register descriptions used by low-level register code.

## Risks
`RegisterInfo` is layout-sensitive and expected to remain trivial. Incorrect register dependency lists can produce stale subregister or superregister values. `RegisterInfo::data` assumes `context_base + byte_offset` is valid for `byte_size`; bad metadata can cause invalid memory access.

## Test/Build Signals
Build signals include failure of the triviality assertion or missing callback signatures. Runtime signals include wrong register display, failed register invalidation, option acceptance on unsupported platforms, and expression materializer failures.
