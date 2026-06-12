# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_placement_new.h

## Purpose
`sanitizer_placement_new.h` provides the sanitizer runtimes with a minimal placement `operator new` implementation. It exists so AddressSanitizer, ThreadSanitizer, and shared sanitizer runtime source files can construct objects in preallocated storage without depending on the C++ standard library's `<new>` header or allocation machinery.

## Important APIs/data structures
The file defines one inline API:

`void *operator new(__sanitizer::usize sz, void *p)` returns the supplied placement pointer unchanged. The size parameter is intentionally unused, matching placement-new semantics.

There are no local data structures. The only sanitizer-specific type is `__sanitizer::usize`, imported from `sanitizer_internal_defs.h`.

## Control flow
The header is guarded by `SANITIZER_PLACEMENT_NEW_H`. After including `sanitizer_internal_defs.h`, it emits a global inline placement-new overload. Runtime control flow is trivial: callers pass a storage pointer, the function immediately returns that pointer, and object construction is performed by the compiler-generated placement-new expression at the returned address.

## Dependencies
The sole dependency is `sanitizer_internal_defs.h` for `__sanitizer::usize`. The file deliberately avoids `<new>` and any allocator headers. Its file comment also states that it should be included only in source files, not other headers, because defining global operators in broadly included headers can create duplicate or surprising overload visibility.

## Integration points
This header is a small support layer for sanitizer runtime implementation files that need in-place construction of internal objects. It integrates at the C++ language level rather than through namespace-scoped sanitizer APIs: including the file makes the placement-new overload available to source files that use `new (buffer) T(...)`.

## Risks
The main risk is accidental broad inclusion. Because the overload is defined at global scope, including it from public or heavily shared headers could affect unrelated translation units or collide with another placement-new declaration strategy. Another risk is assuming this operator allocates memory; it never does, so callers must provide suitably aligned, sufficiently sized storage and must manage object lifetime explicitly.

## Test/build signals
Build success of sanitizer runtime sources using placement new is the primary signal. There are no local assertions or tests in this file. Compile failures would usually indicate missing `__sanitizer::usize`, duplicate incompatible placement-new declarations, or accidental inclusion in contexts where defining a global operator is not acceptable.
