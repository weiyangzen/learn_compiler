# Research: sources/llvm-project/libcxx/include/__functional/mem_fun_ref.h

## Purpose
This header implements removed/deprecated legacy member-function adapters such as `mem_fun_t`, `mem_fun_ref_t`, and their const and one-argument variants.

## Important APIs/Data Structures
The file defines pointer-based adapters (`mem_fun_t`, `const_mem_fun_t`, `mem_fun1_t`, `const_mem_fun1_t`) and reference-based adapters (`mem_fun_ref_t`, `const_mem_fun_ref_t`, `mem_fun1_ref_t`, `const_mem_fun1_ref_t`), plus overloaded `mem_fun` and `mem_fun_ref` factories.

## Control Flow
Each adapter stores a member-function pointer. Pointer adapters call `(__p->*__p_)` on an object pointer; reference adapters call `(__p.*__p_)` on an object reference. One-argument variants forward a single argument by value according to the legacy signature.

## Dependencies
It depends on `binary_function`, `unary_function`, and `__config`.

## Integration Points
These adapters are available in C++14-and-earlier or under `_LIBCPP_ENABLE_CXX17_REMOVED_BINDERS`, preserving source compatibility with pre-`mem_fn` functional code.

## Risks
The adapters are legacy and signature-specific; changing value/reference behavior or typedef inheritance can break old source. Availability must remain tied to removed-binder compatibility controls.

## Test/Build Signals
Tests should cover all factory overloads, const and non-const member functions, zero- and one-argument calls, pointer versus reference adapters, deprecation diagnostics, and compatibility macro builds.
