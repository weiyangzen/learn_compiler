# Research: sources/llvm-project/libclc/opencl/lib/generic/atomic/atomic_def.inc

## Purpose
Generates the main OpenCL atomic operation definitions over supported address spaces, types, and memory order/scope forms.

## Important APIs/Data Structures
Important entry points/data structures are functions `__CLC_DEFINE_ATOMIC`; macros `__CLC_HAVE_64_ATOMIC`, `__CLC_HAVE_FP_ATOMIC`, `__CLC_HAVE_INT_ATOMIC`, `__CLC_ATOMIC_GENTYPE`, `__CLC_FUNCTION_EXPLICIT`, `__CLC_DEFINE_ATOMIC(ADDRSPACE)`. `__CLC_FPSIZE` branches specialize half, float, and double behavior. `__CLC_SCALAR` gates scalar bodies before vector forms are produced by gentype include machinery.

## Control Flow
Control flow is macro-expanded: the including `.cl` file selects function names, operation kind, type, and address space, then this include emits overloads that translate memory order/scope and call the appropriate Clang atomic builtin or store/load primitive.

## Dependencies
It depends on libclc type, overload, and gentype macros.

## Integration Points
It is included by OpenCL `.cl` frontend files listed from `opencl/lib/generic/CMakeLists.txt`, contributing public OpenCL builtin implementations.

## Risks
Primary risks are memory order and scope translation must match OpenCL semantics for every generated overload; half, float, and double branches can diverge in edge-case behavior.

## Test/Build Signals
Test/build signals include successful libclc device-library compilation for all enabled vector widths; coverage for half, float, and double instantiations; atomic semantic tests for memory order, memory scope, return value, and address-space variants.
