# Research: sources/llvm-project/libsycl/include/sycl/__impl/detail/obj_utils.hpp

## Purpose
Defines internal utilities for accessing and constructing public SYCL wrappers from implementation objects.

## Important APIs/Data Structures
`ImplUtils::getSyclObjImpl`, `ImplUtils::createSyclObjFromImpl`, free wrappers, and `HashBase<T>` for hashing object impl handles.

## Control Flow
Public wrapper classes friend `ImplUtils`; implementation code retrieves private `impl` fields or creates wrapper objects without exposing constructors publicly.

## Dependencies
Direct includes/imports: sycl/__impl/detail/config.hpp, cassert, memory, optional, type_traits, utility. Part of the listed libsycl slice; it integrates through the public headers, CMake targets, or the shown implementation wrappers rather than standalone execution.

## Integration Points
For libsycl, this file connects to neighboring declarations/definitions through the object-wrapper and build-system contracts visible in the listed files.

## Risks
This is a central encapsulation bypass. Pointer/reference category mistakes can produce dangling wrappers or unstable hash/equality behavior.

## Test/Build Signals
Compile/link signal from all object wrappers and their `std::hash` specializations.
