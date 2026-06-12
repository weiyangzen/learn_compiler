# Research: sources/llvm-project/lldb/tools/lldb-fuzzer/utils/TempFile.h

## Purpose
Declares the RAII temp file helper used by fuzzer harnesses.

## Important APIs/Data Structures
Defines class `lldb_fuzzer::TempFile` with default constructor, destructor, static `Create(uint8_t *data, size_t size)`, `GetPath()`, and private `llvm::SmallString<128> m_path`.

## Control Flow
Callers request `Create`, receive `nullptr` on creation failure, use `GetPath()` to pass the file to LLDB APIs, and rely on destruction to remove the file.

## Dependencies
Depends on LLVM `SmallString`, `StringRef`, and support headers. The implementation lives in `TempFile.cpp`.

## Integration Points
Integrates with `lldbFuzzerUtils` and fuzzer harnesses such as `lldb-target-fuzzer`.

## Risks
The header lacks an include guard in the inspected file, so repeated inclusion in one translation unit could be risky if not protected elsewhere by build patterns. `GetPath` returns a `StringRef` tied to object lifetime.

## Test/Build Signals
Build signal is successful compilation of consumers and `TempFile.cpp`; runtime signal is correct temp path lifetime across fuzzer iterations.
