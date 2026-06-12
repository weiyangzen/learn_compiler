# Research: sources/llvm-project/compiler-rt/lib/asan/AIX/asan_cxx.link_with_main_exec.txt

## Purpose

`asan_cxx.link_with_main_exec.txt` lists C++ operator new/delete symbols that AIX ASan DSOs resolve from the main executable.

## Important APIs/Data Structures

The file contains mangled C++ allocation and deallocation symbols for scalar and array new/delete, nothrow overloads, aligned overloads, and sized delete variants.

## Control Flow

There is no executable control flow. The file is consumed as link configuration so ASan C++ allocation interceptors are visible to AIX-linked code in the same model as the C ASan symbol list.

## Dependencies

The entries depend on the C++ ABI mangling used by the compiler and the ASan C++ runtime object library that implements these operator wrappers.

## Integration Points

`lib/asan/CMakeLists.txt` installs/registers this file on AIX with `add_compiler_rt_cfg(asan_cxx_symbols_...)`.

## Risks

The symbol set must stay synchronized with supported C++ allocation overloads. Missing aligned or sized variants can leave instrumented C++ code unresolved or bypass ASan allocation tracking.

## Test/Build Signals

AIX C++ ASan builds should link code using ordinary, array, nothrow, aligned, and sized new/delete forms. Runtime signals include allocations being routed through ASan and alloc/dealloc mismatch checks working for C++ operators.
