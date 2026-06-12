# Research: sources/llvm-project/libcxx/include/__cxx03/__configuration/abi.h

## Purpose
`abi.h` centralizes libc++ ABI configuration macros for the C++03 header partition, selecting ABI version behavior, layout options, exported legacy definitions, and platform-specific compatibility switches.

## Important APIs/Data Structures
The file defines macros such as `_LIBCPP_ABI_VERSION`, `_LIBCPP_ABI_NAMESPACE`, numerous `_LIBCPP_ABI_*` feature/layout toggles, deprecated ABI compatibility toggles, bounded-iterator switches, and ABI tag helpers like `_LIBCPP_ABI_LLVM18_NO_UNIQUE_ADDRESS`.

## Control Flow
Preprocessor conditionals choose defaults based on ABI version, object format, compiler, target platform, and build configuration. There is no runtime behavior; the macros shape declarations and layouts in other headers.

## Dependencies
It depends on compiler/platform configuration indirectly through macros such as `_LIBCPP_COMPILER_CLANG_BASED`, object-format macros, and target platform defines.

## Integration Points
Almost every libc++ public type layout and symbol namespace decision can depend on this header through `__config`. It is a core ABI contract between headers, the built library, and already-compiled user objects.

## Risks
Changing any enabled macro can break binary compatibility by altering layout, inline namespaces, exported symbols, iterator types, hash results, or vtable signatures. Platform-specific defaults must match previously shipped libc++ ABIs.

## Test/Build Signals
Build signals include consistent namespace and layout macro expansion across all headers. ABI tests, symbol list checks, layout/static_assert tests, and cross-version compatibility tests are the important validation signals.
