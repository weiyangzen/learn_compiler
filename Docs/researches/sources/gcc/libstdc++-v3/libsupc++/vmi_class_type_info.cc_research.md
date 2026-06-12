# Research: sources/gcc/libstdc++-v3/libsupc++/vmi_class_type_info.cc

## Purpose
Provides the RTTI and `dynamic_cast` support logic for classes described by `__vmi_class_type_info`, i.e. hierarchies with multiple and/or virtual inheritance. This is one of the key runtime implementations behind cross-casts, downcasts, and ambiguity detection.

## Important APIs/Data Structures
- `__vmi_class_type_info::~__vmi_class_type_info()`: trivial out-of-line destructor.
- `__do_find_public_src(...)`: recursively determines whether a source subobject is reachable through a public path.
- `__do_dyncast(...)`: main `dynamic_cast` search engine for multiple-inheritance hierarchies.
- `__do_upcast(...)`: resolves upcast reachability and ambiguity.
- Key data structures come from `tinfo.h`: `__base_count`, `__base_info[]`, `__sub_kind`, `__dyncast_result`, and `__upcast_result`.

## Control Flow
The implementation recursively traverses base-class descriptors, adjusting pointers with `convert_to_base` and carrying access-path flags through the search. `__do_dyncast` does an opportunistic two-pass walk when it can predict a likely destination address from `src2dst`, then merges or disambiguates competing results using `whole2src`, `whole2dst`, and `dst2src`. `__do_upcast` performs a similar recursive walk but focuses on whether one base path reaches the requested destination type without ambiguity.

## Dependencies
Relies entirely on the RTTI framework in `tinfo.h`, especially base metadata, pointer-adjustment helpers, and the bitmask values that encode public/private/virtual reachability and diamond/repeated-base properties.

## Integration Points
This file is linked into libsupc++ and is consumed indirectly by compiler-emitted RTTI operations and `dynamic_cast`. It cooperates with the sibling `__class_type_info` implementations through virtual dispatch into `__do_find_public_src`, `__do_dyncast`, and `__do_upcast`.

## Risks
The algorithm is correctness-critical and highly stateful: subtle mistakes in access-path propagation, ambiguity resolution, or pointer adjustment can produce invalid casts or reject valid ones. The recursive descent also depends on the base metadata accurately describing repeated and diamond-shaped hierarchies; otherwise the short-circuit logic becomes unsound.

## Test/Build Signals
There are no local tests in the file, but its structure clearly targets ABI conformance and RTTI behavior. The presence of explicit handling for public/private bases, virtual inheritance, ambiguous destinations, and repeated-base flags is the strongest signal that regression coverage should come from dynamic-cast and inheritance-layout tests elsewhere in the libstdc++ testsuite.
