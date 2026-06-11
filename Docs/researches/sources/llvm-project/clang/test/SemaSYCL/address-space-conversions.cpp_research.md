# Research: sources/llvm-project/clang/test/SemaSYCL/address-space-conversions.cpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaSYCL/address-space-conversions.cpp`
Purpose: semantic coverage for SYCL/OpenCL named address-space pointer/reference conversions. Important symbols: overloaded `bar/foo`, `baz`, template `tmpl`, pointers `GLOB/PRIV/LOC/NoAS/GLOB_HOST/GLOB_DEVICE`. Dependencies: `-fsycl-is-device -verify`. Integration role: locks disallowed implicit/explicit casts between disjoint address spaces, while still permitting conversions to generic/plain pointers where the model allows it. Risks: overloaded-function resolution and address-space qualifier rules are easy to regress together. Study notes: this file is a good map of which conversions are intentionally asymmetric.
