# Research: sources/llvm-project/lldb/tools/lldb-fuzzer/utils/TempFile.cpp

## Purpose
Implements RAII temporary-file creation and cleanup for fuzzer inputs.

## Important APIs/Data Structures
Key APIs are `llvm::sys::fs::createTemporaryFile`, `llvm::raw_fd_ostream`, `llvm::sys::fs::remove`, and `TempFile::Create`/destructor. The object stores a `SmallString` path defined in the header.

## Control Flow
`Create` allocates a `TempFile`, asks LLVM filesystem support for a `lldb-fuzzer` temporary path with `input` suffix, writes the input bytes to the returned FD, closes the stream, and returns the object. The destructor removes the path if non-empty.

## Dependencies
Depends on LLVM filesystem and raw stream support plus the local `TempFile.h` declaration.

## Integration Points
Used by target/object-file fuzzers that need an on-disk file path to feed APIs that do not accept memory buffers.

## Risks
If stream writes fail, the current implementation does not surface the error. Cleanup uses recursive remove with `true`, so correctness depends on `m_path` always being a file path created by LLVM.

## Test/Build Signals
Build signal is `lldbFuzzerUtils`; runtime signal is fuzzer inputs producing temporary files that are removed after each iteration.
