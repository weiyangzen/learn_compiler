# Research: sources/gcc/libstdc++-v3/testsuite/tr1/6_containers/unordered_multimap/requirements/explicit_instantiation.cc

## Purpose
This compile-focused requirements test checks `unordered_multimap` support for explicit template instantiation.

## Important APIs/Data Structures
Template instantiation or template-signature coverage is driven by `std::tr1::unordered_multimap<string, float>`, `std::tr1::unordered_multimap<string, int, hash<string>, equal_to<string>, allocator<pair<const string, int> > >`, `std::tr1::unordered_multimap<string, float, hash<string>, equal_to<string>, allocator<char> >`, `std::tr1::__unordered_multimap<string, int, hash<string>, equal_to<string>, allocator<pair<const string, int> >, true>`. Important library-facing types and traits include `__unordered_multimap`. The exercised operations are `unordered_multimap`, which identify the exact TR1/TR2 entry points or member functions under test.

## Control Flow
There is no runtime path here; the translation unit succeeds only if the explicit template instantiation compiles and links as required.

## Dependencies
Primary includes are `<string>`, `<tr1/unordered_map>`.

## Integration Points
This file is wired into the libstdc++ testsuite through DejaGnu comment directives and the conventional test-driver shape used by surrounding conformance tests. Its integration target is the TR1 container implementation, so failures usually implicate container API contracts, iterator rules, allocator propagation, or defect-regression behavior rather than unrelated runtime code.

## Risks
Because this is compile-only coverage, it can miss runtime bugs such as incorrect state transitions, allocator bookkeeping mistakes, or bad return values. Use of implementation-detail types makes the test valuable for libstdc++ internals but also couples it to internal naming and node-layout assumptions. Broad namespace imports increase the chance of accidental overload pickup, which is useful for conformance smoke tests but can hide the exact declaration source.

## Test/Build Signals
- Test mode: `compile`.
- DejaGnu directive: `dg-do compile`.
- Success depends on the explicit instantiation statement compiling cleanly.
