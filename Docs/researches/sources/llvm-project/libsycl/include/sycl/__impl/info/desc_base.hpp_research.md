# Research: sources/llvm-project/libsycl/include/sycl/__impl/info/desc_base.hpp

## Purpose
Provides the descriptor-tag mechanism used to constrain `get_info` template parameters.

## Important APIs/Data Structures
Defines `info_desc_tag<Desc, DescOf>` and `is_info_desc<Desc, DescOf>` that exposes `Desc::return_type` only for matching descriptors.

## Control Flow
Object headers define descriptors inheriting from `info_desc_tag`; `get_info` signatures use `is_*_info_desc_t` aliases so invalid descriptors fail substitution.

## Dependencies
Direct includes/imports: sycl/__impl/detail/config.hpp. Part of the listed libsycl slice; it integrates through the public headers, CMake targets, or the shown implementation wrappers rather than standalone execution.

## Integration Points
For libsycl, this file connects to neighboring declarations/definitions through the object-wrapper and build-system contracts visible in the listed files.

## Risks
Incorrect tags make valid info queries fail to compile or invalid queries compile with wrong return types.

## Test/Build Signals
Compile-time SFINAE behavior in device/platform/context/event info APIs.
