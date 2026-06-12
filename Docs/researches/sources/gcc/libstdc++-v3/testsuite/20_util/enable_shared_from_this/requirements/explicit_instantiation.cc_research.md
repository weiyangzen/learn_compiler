# Research: sources/gcc/libstdc++-v3/testsuite/20_util/enable_shared_from_this/requirements/explicit_instantiation.cc

## Purpose
Exercises `std::enable_shared_from_this` ownership propagation and member APIs. The file is a requirements/traits compliance test rather than a runtime scenario. It primarily enforces compile-time/library-contract guarantees using preprocessing or type-system checks.

## Important APIs/Data Structures
Key APIs and macros: `std::enable_shared_from_this<const`, `std::enable_shared_from_this<int>`, `std::enable_shared_from_this<Incomplete>`.
Notable local or instantiated types: `std`, `Incomplete`.

## Control Flow
The file has no substantial runtime helper functions and instead relies on namespace-scope declarations or assertions.

## Dependencies
Direct includes: `<memory>`. Testsuite directives: `{ dg-do compile { target c++11 } }`; `{ dg-require-effective-target hosted }`.

## Integration Points
The file exercises the handshake between `enable_shared_from_this` subobjects and `shared_ptr` control-block ownership. Language-version directives make the test part of the library’s standards-mode compatibility matrix.

## Risks
Risk is concentrated in silent conformance drift: template or library changes can alter the intended contract without obvious runtime failures elsewhere.

## Test/Build Signals
Primary build signal comes from DejaGNU directives: `{ dg-do compile { target c++11 } }`; `{ dg-require-effective-target hosted }`.
