# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerExtFunctionsWeak.cpp

## Purpose
This file implements `ExternalFunctions` resolution for ELF-like platforms using weak symbols. It lets libFuzzer refer to optional sanitizer/user functions without forcing them to be linked.

## Important APIs and Data Structures
The file declares every `.def` entry as an `extern "C"` weak default-visibility function. `CheckFnPtr` prints a warning for missing warn-enabled entries. The constructor copies each weak symbol address into the corresponding `ExternalFunctions` field.

## Control Flow
At load/link time, weak undefined functions resolve to null if no definition is present. During `ExternalFunctions` construction, macro expansion assigns each field and checks whether the resolved pointer is null.

## Dependencies
The implementation is enabled for Linux, NetBSD, Fuchsia, FreeBSD, and Emscripten according to `FuzzerPlatform.h`. It depends on weak-symbol support, `FuzzerExtFunctions.h`, and `FuzzerIO.h`.

## Integration Points
This is the normal resolver for Linux-style libFuzzer runtimes. It supports optional `LLVMFuzzerCustomMutator`, `LLVMFuzzerInitialize`, sanitizer report hooks, and leak/MSan utilities used throughout the driver and fuzzer loop.

## Risks
Weak symbol semantics vary by object format, which is why this file is platform-guarded. The cast through `uintptr_t` in the check path is used to silence direct function-to-object pointer issues, but portability still relies on compiler/linker support. Missing symbols must be tolerated by all callers unless they are warned and never called.

## Test and Build Signals
Signals include clean ELF-platform builds, null fields when optional hooks are absent, non-null fields when a fuzzer target defines user hooks, and warnings only for `.def` entries marked warn-if-missing.
