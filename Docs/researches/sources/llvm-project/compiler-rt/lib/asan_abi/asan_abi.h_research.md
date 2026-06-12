# Research: sources/llvm-project/compiler-rt/lib/asan_abi/asan_abi.h

## Purpose
This header declares the ASan stable ABI interface: a compact set of C-callable functions intended to mediate between compiler-emitted ASan calls and an implementation runtime.

## Important APIs/Data Structures
The API groups cover global registration, dynamic library initialization, `memcpy`/`memmove`/`memset`, runtime startup, load/store reporting, load/store checks, poison queries, poisoning operations, shadow byte setting, stack poisoning, intra-object redzones, C++ array cookies, fake stacks, alloca poisoning, and fake-stack allocation/free.

## Control Flow
There is no executable control flow. `__BEGIN_DECLS`/`__END_DECLS` enforce C linkage when included from C++.

## Dependencies
It depends on `<stdbool.h>`, `<stddef.h>`, `<sys/cdefs.h>`, and `<sys/types.h>`.

## Integration Points
`asan_abi_shim.cpp` includes this header and maps legacy ASan entry points onto these stable ABI functions. `asan_abi.cpp` defines stub implementations matching the declarations.

## Risks
Signature stability is the core contract. Any parameter-order mismatch between the shim and this header changes runtime behavior while still potentially compiling.

## Test/Build Signals
Successful compilation of both shim and implementation is the first signal. ABI tests should verify forwarding semantics for every function group.
