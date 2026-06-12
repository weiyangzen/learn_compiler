# Research: sources/gcc/libitm/alloc_cpp.cc

## Purpose
Implements the C++ transactional allocation wrappers for global `new`, `new[]`, `delete`, and their sized and `nothrow` variants. Its job is to expose the ABI-mandated mangled symbols while keeping libitm independent from a hard runtime dependency on libstdc++.

## Important APIs/Data Structures
The file hand-constructs mangled symbol names with `MANGLE_SIZE_T` and exports wrappers such as `_ZGTtnwX`, `_ZGTtnaX`, `_ZGTtdlPv`, and `_ZGTtdlPvX`. It also declares weak references to the real operator new/delete symbols and uses small helper wrappers like `del_opnt`, `del_opvnt`, and `delsz_opnt` to normalize `nothrow` deletes.

## Control Flow
Each transactional `new` wrapper calls the underlying weak operator, then logs the allocation with the matching delete callback if allocation succeeded. Each transactional `delete` wrapper records a deferred deallocation through `gtm_thr()->forget_allocation` rather than invoking the real delete immediately.

## Dependencies
Includes `libitm_i.h` and depends on `MANGLE_SIZE_T` from configure logic in `acinclude.m4`. It also depends on `gtm_thr()` and the allocation log implementation in `alloc.cc`, plus toolchain support for ELF weak references or the fallback stubs compiled under `!HAVE_ELF_STYLE_WEAKREF`.

## Integration Points
This file is the C++ ABI boundary for transactional memory allocation. It integrates configuration output, linker symbol resolution, and transaction lifecycle code so that compiler-generated TM calls can map back to the correct operator family.

## Risks
Incorrect `size_t` mangling or weak-reference handling would silently export the wrong wrapper names or misbind to missing operators. The code also assumes the `nothrow_t` argument is layout-insignificant enough to ignore, which is pragmatic but inherently ABI-sensitive.

## Test/Build Signals
Useful signals are link tests checking that the expected mangled wrappers are present and runtime tests covering commit/abort for scalar, array, sized-delete, and `nothrow` paths. Compilation issues here often trace back to `MANGLE_SIZE_T`, weak symbol support, or mismatched C++ ABI expectations.
