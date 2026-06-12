# Research: sources/llvm-project/libcxx/include/__memory/unique_ptr.h

## Purpose

Implements libc++'s `std::unique_ptr`, `default_delete`, array specialization, comparisons, hashing, `make_unique`, and C++20/23/26 related refinements.

## Important APIs/data structures

Important public APIs are `default_delete<T>`, `default_delete<T[]>`, `unique_ptr<T, D>`, `unique_ptr<T[], D>`, `make_unique`, `make_unique_for_overwrite`, comparison operators including spaceship forms, null comparisons, `swap`, and `hash<unique_ptr<T,D>>`. Internals include deleter SFINAE helpers, pointer/deleter compression, array-bounds checker types, private constructors for sized array allocations, and bounded-array ABI conditionals.

## Control flow

A scalar `unique_ptr` stores a pointer and deleter, deletes copy operations, moves by releasing the source, and destroys by calling `reset()`. `reset()` exchanges the pointer then invokes the deleter on the old pointer if non-null. The array specialization adds `operator[]`, pointer-conversion constraints, and optional stored bounds for assertions. Factory helpers allocate objects or arrays and return owning wrappers, deleting bounded-array overloads where the standard requires.

## Dependencies

Depends on compressed pairs, pointer traits, `default_delete`, type traits, comparison concepts, exception/new support, bounds assertions, and allocator-free raw `new`/`delete` semantics.

## Integration points

Used across libc++ and user code as the move-only ownership primitive. `shared_ptr` constructors adopt from it, ostream overloads print its raw pointer, and containers can store it because it supplies move, swap, comparison, and hashing behavior.

## Risks

Constructor SFINAE and deleter reference rules are subtle and ABI-sensitive. Array pointer conversion must prevent unsafe base/derived deletion; bounds instrumentation must not alter layout unless the configured ABI permits. Reset/release mistakes cause leaks or double deletes.

## Test/build signals

Build signals include unique pointer conformance tests across language modes, incomplete-type tests, custom pointer/deleter tests, array conversion diagnostics, and bounded unique pointer ABI configurations. Runtime signals are correct move/release/reset behavior, deleter invocation counts, bounds assertions, factory initialization, and hash/comparison behavior.
