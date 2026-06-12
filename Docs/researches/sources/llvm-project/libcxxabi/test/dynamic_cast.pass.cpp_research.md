# Research: sources/llvm-project/libcxxabi/test/dynamic_cast.pass.cpp

## Purpose

This test validates `dynamic_cast` behavior for complex inheritance graphs that previously exposed LLVM PR33425, PR33487, and PR33439. It focuses on casts involving inaccessible bases, virtual bases, repeated subobjects, and ambiguous paths.

## Important APIs and Data Structures

The file defines padding typedefs to create large object layouts and five namespaces with independent hierarchies. Each namespace stores a global most-derived object and a base pointer, then compares `dynamic_cast` results with `static_cast` results or null.

## Control Flow

`main` calls `t1::test` through `t5::test`. Each test starts from a base-class pointer and attempts casts to related types. Successful casts must equal the appropriate subobject address; invalid or ambiguous casts must return null.

## Dependencies

The test depends on RTTI, polymorphic classes, compiler emission of hierarchy metadata for public, protected, and virtual bases, and libcxxabi's dynamic cast implementation. It is expected to fail with built libraries before LLVM 9.

## Integration Points

It exercises libcxxabi's `__dynamic_cast` search through nontrivial class graphs and the interpretation of access, ambiguity, and virtual-base relationships.

## Risks

Large padding stresses offset calculations and prevents small-layout assumptions. Inaccessible or duplicated bases can make a type present but not legally reachable, so search algorithms must distinguish existence from valid castability.

## Test and Build Signals

Lit marks `using-built-library-before-llvm-9` as XFAIL. Passing means all namespace tests return the exact expected pointer or null values without assertions.
