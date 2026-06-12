# Research: sources/gcc/libstdc++-v3/testsuite/ext/slist/requirements/explicit_instantiation.cc

## Purpose
This compile-only test ensures `__gnu_cxx::slist<int>` supports explicit template instantiation.

## Important APIs/Data Structures
It explicitly instantiates `template class __gnu_cxx::slist<int>;`.

## Control Flow
There is no runtime path; compilation success confirms the container definition is complete enough for explicit instantiation.

## Dependencies
The file depends on `<ext/slist>`.

## Integration Points
It guards template completeness for the SGI singly linked list extension.

## Risks
It does not exercise any runtime behavior, allocator specialization, or member function correctness.

## Test/Build Signals
The file is marked `{ dg-do compile }`.
