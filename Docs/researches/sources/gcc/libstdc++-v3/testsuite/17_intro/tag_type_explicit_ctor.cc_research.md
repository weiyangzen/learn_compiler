# Research: sources/gcc/libstdc++-v3/testsuite/17_intro/tag_type_explicit_ctor.cc

## Purpose
This negative compile test verifies that standard tag types such as `std::nothrow_t`, `std::piecewise_construct_t`, `std::allocator_arg_t`, and lock-tag types keep their constructors explicit.

## Important APIs/Data Structures
The file declares overloads that take each tag type, direct-initializes valid instances, and then deliberately uses copy-list-initialization and brace elision at call sites that should be rejected. The key data structures are the standard tag-type objects themselves.

## Control Flow
Compilation checks two paths: valid direct construction/call syntax that should succeed, and implicit construction forms annotated with dg errors that should fail. Hosted-only lock-tag checks are conditionally enabled.

## Dependencies
Dependencies are `<new>`, `<utility>`, `<memory>`, optional `<mutex>`, and dg expected-error annotations.

## Integration Points
It protects API design guarantees that depend on explicit tag construction, which in turn affects overload resolution and accidental implicit conversions in user code.

## Risks
Negative tests are compiler-diagnostic sensitive. They validate explicitness but not broader behavioral semantics of the tag types.

## Test/Build Signals
Compile-time negative signal: // { dg-do compile { target c++11 } }.
