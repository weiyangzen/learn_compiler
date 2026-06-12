# Research: sources/gcc/libstdc++-v3/libsupc++/cxxabi.h

## Purpose
Declares the exported C++ ABI surface of `libsupc++`: array helpers, guard variables, termination hooks, TLS destructors, exception helpers, demangling, and RTTI support types.

## Important APIs/Data Structures
Key exported or locally significant symbols are __cxa_cdtor_return_type, __cxa_cdtor_type, __cxa_vec_new, __cxa_vec_new2, __cxa_vec_new3, __cxa_vec_ctor_return_type, __cxa_vec_ctor, __cxa_vec_cctor, and 34 more. Visible dependencies include <stddef.h>, <bits/c++config.h>, <bits/cxxabi_tweaks.h>, <bits/cxxabi_forced.h>, <bits/cxxabi_init_exception.h>, <typeinfo>, with important configuration macros such as _CXXABI_H. Important declarations include the `__cxa_vec_*` array helpers, guard-variable APIs, DSO and TLS destructor hooks, demangling, and the RTTI node classes in namespace `__cxxabiv1`.

## Control Flow
This header is declarative rather than procedural. Its control surface is the grouping of ABI entry points that compiler output and runtime code rely on, with C-compatible declarations first and richer C++ RTTI declarations later in the file.

## Dependencies
Direct includes are <stddef.h>, <bits/c++config.h>, <bits/cxxabi_tweaks.h>, <bits/cxxabi_forced.h>, <bits/cxxabi_init_exception.h>, <typeinfo>.

## Integration Points
Compiler-generated code, libstdc++ headers, and external runtimes all integrate through these declarations. Many other files in this work item are concrete implementations of entry points first declared here.

## Risks
Any signature or visibility mismatch here is an ABI break. Because compiler output and external libraries hard-code these entry points, even small declaration drift can cause silent ODR or link failures.

## Test/Build Signals
The build signal is broad: nearly every `libsupc++` translation unit includes or depends on declarations from this header. Functional validation comes from array new/delete, static local initialization, RTTI, demangling, and exception propagation tests.
