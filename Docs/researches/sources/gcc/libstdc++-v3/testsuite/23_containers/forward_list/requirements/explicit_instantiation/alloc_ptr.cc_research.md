# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/forward_list/requirements/explicit_instantiation/alloc_ptr.cc

## Purpose
- This file checks that explicit instantiation of std::forward_list and its related templates remains
valid under the selected allocator or pointer model, guarding ABI-sensitive template emission paths.

## Important APIs/Data Structures
- Key APIs and hooks in this file are `std::forward_list`, `insert_after`, `insert_range_after`,
`prepend_range`, `assign`, `assign_range`, `remove_if`, `unique`, `merge`, `sort`.
- Locally declared helper types include `std`, `Pointer`, `Allocator`, `NonTrivial`.

## Control Flow
- The test logic is organized around `deallocate`, `test_template_members`.
- The file uses helper test functions without much additional orchestration; the testsuite harness
treats successful execution or compilation of those helpers as the pass condition.

## Dependencies
- Header dependencies are centered on `<forward_list>`, `<testsuite_allocator.h>`,
`<testsuite_iterators.h>`.
- The non-standard dependencies are `testsuite_allocator.h` for custom allocator models,
`testsuite_iterators.h` for iterator and range adapters.
- Macro and ABI sensitivity appears through `_GLIBCXX_USE_ALLOC_PTR_FOR_FWD_LIST`,
`__cpp_lib_ranges_to_container`, `__gnu_cxx`, `__gnu_test`.
- Build behavior is further constrained by DejaGnu directives such as `{ dg-do compile { target c++11
} }`.

## Integration Points
- The file integrates with the libstdc++ testsuite rather than the end-user library surface alone;
pass or fail is interpreted through DejaGnu directives and the semantics of std::forward_list.
- Explicit-instantiation cases sit close to ABI and code-generation boundaries because they force
concrete template emission for container internals and allocator-related members.

## Risks
- The main regression risk is that internal changes to std::forward_list preserve compilation but
subtly alter the semantic guarantee this file is asserting.
- Allocator and instantiation coverage is fragile around ABI macros, propagation traits, and fancy-
pointer support; niche configurations can break without affecting common builds.

## Test/Build Signals
- Direct test-driver signals: `{ dg-do compile { target c++11 } }`.
- The file mostly acts as a compile-only or instantiation-only probe, so successful compilation is the
primary signal.
