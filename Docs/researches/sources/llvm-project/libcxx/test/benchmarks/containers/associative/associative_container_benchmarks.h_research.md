# Research: sources/llvm-project/libcxx/test/benchmarks/containers/associative/associative_container_benchmarks.h

## Purpose
Provides a generic benchmark suite for associative containers, covering construction, assignment, insertion, erasure, and query operations.

## Important APIs/Data Structures
Defines `support::adapt_operations<Container>` customization points and `associative_container_benchmarks<Container>(std::string)`. Uses PMR allocators, type traits, ranges zip in C++23, batch scratch storage, and Google Benchmark registration.

## Control Flow
The suite generates unique keys, maps them to container value types, then registers many operations with size arguments. Constructors use placement new and explicit destruction; mutating operations pause timing to restore containers; query benchmarks call find/count/contains and ordered lower/upper/equal_range when available.

## Dependencies
Depends on container-specific `adapt_operations` specializations, `<memory_resource>`, `<ranges>`, type traits, and `GenerateInput.h`.

## Integration Points
Included by associative container benchmark translation units such as map, set, unordered, multimap, and flat container benchmarks.

## Risks
Container adapters must correctly define value/key conversion, insertion result extraction, and allocator rebinding. Some branches are conditional on ordered, map-like, multi-key, or C++23 support; the zip-view insert block contains two `ResumeTiming()` calls in the source, which is a notable maintenance risk.

## Test/Build Signals
Signals include successful template instantiation for a target container and all registered operations respecting their size arguments without invalid iterator or allocator failures.
