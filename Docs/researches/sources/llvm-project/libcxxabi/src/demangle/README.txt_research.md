# Research: sources/llvm-project/libcxxabi/src/demangle/README.txt

## Purpose
`README.txt` explains the role and maintenance model of the generic Itanium name demangler library. It identifies the library's main job as converting mangled C++ symbols such as `_Z1fv` into readable names such as `f()`, and notes that parser infrastructure can also support simple analysis or partial-demangler queries in LLVM.

## Important APIs/Data Structures
The README does not define code APIs, but it names the main conceptual API surface: the CRTP `ManglingParser` base for analyzing mangled names, LLVM's opaque `ItaniumPartialDemangler`, and libc++abi's `__cxa_demangle` implementation.

It also establishes the source-of-truth data relationship: `libcxxabi/src/demangle` is canonical for the core generic demangler, and selected files are copied to `llvm/include/llvm/Demangle`.

## Control Flow
The maintenance flow described is: make changes first in libc++abi's demangle directory, then run `libcxxabi/src/demangle/cp-to-llvm.sh` to overwrite the LLVM copies of the shared core library.

Testing flow is split between libc++abi demangle tests and LLVM Demangle unit tests. LLVM-only tests are intended for behavior outside the shared core library.

## Dependencies
The README states an important dependency constraint: the generic demangler must work in libc++abi and cannot introduce code that depends on the libc++ dylib. It also points to `DEMANGLE_NAMESPACE_BEGIN` as the mechanism for anonymous/internal namespace handling.

## Integration Points
libc++abi integrates the demangler to implement `__cxa_demangle`, which is part of the Itanium ABI. LLVM integrates a copied version because it cannot depend on a system `__cxa_demangle`, especially on platforms without one or where the system demangler lacks support for current language features.

`cp-to-llvm.sh` is the documented bridge between the canonical libc++abi files and the LLVM include-tree copy.

## Risks
The README warns that the copy script blindly overwrites LLVM's generic demangler copies. Unreviewed local LLVM changes can be lost during sync.

Another risk is architectural drift: the monorepo still maintains duplicated core demangler files even though a future shared library could remove duplication. Until then, developers must remember to keep copies synchronized.

Adding libc++ dylib dependencies or non-anonymous external linkage would violate the stated low-level runtime constraints.

## Test/Build Signals
The named test signals are `libcxxabi/test/{unit,}test_demangle.cpp` and `llvm/unittests/Demangle`. The README also strongly recommends libFuzzer for non-trivial changes, pointing to `libcxxabi/fuzz/cxa_demangle_fuzzer.cpp` and LLVM's LibFuzzer documentation.
