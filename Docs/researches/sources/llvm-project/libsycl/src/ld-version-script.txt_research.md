# Research: sources/llvm-project/libsycl/src/ld-version-script.txt

## Purpose
This linker version script controls the exported symbol surface of the libsycl shared library.

## Important APIs/Data Structures
The `global` section exports mangled symbols in the `sycl` namespace, related RTTI/typeinfo/vtables, and C hooks `__sycl_register_lib` and `__sycl_unregister_lib`. The `local` section hides everything else.

## Control Flow
At link time, the linker uses these patterns to decide dynamic symbol visibility. Runtime registration hooks remain callable by compiler-generated offload wrapper objects, while implementation details stay local.

## Dependencies
The script depends on Itanium C++ ABI mangling conventions for the `_ZN...`, `_ZTI...`, `_ZTS...`, and `_ZTV...` symbol patterns. It also depends on the program manager exporting the C hook names exactly.

## Integration Points
`program_manager.cpp` defines the exported hooks. Public SYCL APIs implemented throughout `src` are exported through namespace-based mangled patterns.

## Risks
The script is broad for `sycl::*` but narrow for non-sycl helper names. Any public ABI symbol outside the `sycl` namespace must be explicitly added. Mangling assumptions may not transfer cleanly to non-ELF or non-Itanium environments.

## Test/Build Signals
Linking libsycl and then running tools/tests such as `sycl-ls` validates that required public symbols and registration hooks are visible.
