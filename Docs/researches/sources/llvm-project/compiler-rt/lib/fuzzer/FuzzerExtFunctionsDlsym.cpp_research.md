# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerExtFunctionsDlsym.cpp

## Purpose
This file implements `ExternalFunctions` symbol resolution with `dlsym` for Apple platforms. It avoids exposing Apple users to linker flags that would be needed for weak undefined symbols.

## Important APIs and Data Structures
The key helper is `GetFnPtr<T>(const char *FnName, bool WarnIfMissing)`, which calls `dlsym(RTLD_DEFAULT, FnName)` and optionally prints `dlerror()` detail. The constructor assigns every `ExternalFunctions` member by expanding `FuzzerExtFunctions.def`.

## Control Flow
For each external function name, the constructor invokes `GetFnPtr`. `GetFnPtr` clears prior dynamic-loader errors, looks up the symbol, prints a warning if requested and missing, and casts the raw address to the requested function pointer type.

## Dependencies
The implementation is guarded by `LIBFUZZER_APPLE` from `FuzzerPlatform.h`. It depends on `FuzzerExtFunctions.h`, `FuzzerIO.h`, and `<dlfcn.h>`.

## Integration Points
This is the Apple implementation selected by the build's platform macros. It feeds the same `EF` global used by the driver and runtime logic, preserving a common external-hook interface across platforms.

## Risks
`reinterpret_cast` from `void *` to function pointer is platform-specific but standard practice for `dlsym`-style code. Missing required sanitizer functions become warnings only when their `.def` entry requests it. Resolution from `RTLD_DEFAULT` depends on final link/load visibility.

## Test and Build Signals
Signals include successful Apple compilation, no Linux selection of this path, warnings for missing warn-enabled hooks, and custom/user sanitizer functions becoming non-null when exported by the process.
