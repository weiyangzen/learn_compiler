# Research: sources/llvm-project/libcxx/include/__memory_resource/memory_resource.h

## Purpose

Defines the core polymorphic memory resource abstraction used by `std::pmr`.

## Important APIs/data structures

Important APIs are `pmr::memory_resource::allocate`, `deallocate`, `is_equal`, the pure virtual hooks `do_allocate`, `do_deallocate`, `do_is_equal`, comparison operators, `new_delete_resource`, `set_default_resource`, `get_default_resource`, and `null_memory_resource`.

## Control flow

Public allocation and deallocation forward to virtual hooks, preserving byte count and alignment. Equality first checks object identity and then calls `do_is_equal`. Default-resource functions expose process-level PMR resource selection through exported ABI functions.

## Dependencies

Depends on PMR forward declarations, size/alignment types, comparison utilities, and exported ABI availability macros.

## Integration points

All PMR allocators and resources inherit from or store `memory_resource`. `polymorphic_allocator`, pool resources, and monotonic resources use this header as their common dispatch contract.

## Risks

Virtual ABI stability is critical. Alignment and size must be passed exactly to upstream resources. Equality semantics must not confuse identity with substitutability, and default-resource changes can affect unrelated PMR containers.

## Test/build signals

Build signals include PMR availability tests and ABI/export checks. Runtime signals include custom resource allocation/deallocation forwarding, null resource throwing behavior, default resource replacement, and equality dispatch tests.
