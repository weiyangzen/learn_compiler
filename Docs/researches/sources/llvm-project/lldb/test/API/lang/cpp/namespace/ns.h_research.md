# Research: sources/llvm-project/lldb/test/API/lang/cpp/namespace/ns.h

## Purpose
- Header fixture that declares C++ types, templates, functions, or module/PCH content used by sibling LLDB API tests.

## Important APIs and Data Structures
- Includes: `<cstdio>`.
- Namespaces: `A`, `B`.
- Functions/methods seen: `test_lookup_at_global_scope`, `test_lookup_at_file_scope`, `test_lookup_before_using_directive`, `test_lookup_after_using_directive`, `func`, `foo`, `printf`, `func2`, `test_lookup_at_ns_scope`, `test_lookup_at_nested_ns_scope`, `test_lookup_at_nested_ns_scope_after_using`.
- Notable variables/data members detected: `A`, `B`.

## Control Flow
- Control flow is provided through the declared/defined helper functions and methods invoked by sibling fixture files or debugger expressions.
- Template instantiation or specialization participates in the observable debug-info/type state.

## Dependencies
- Direct textual dependencies are the included headers listed above.
- Sibling listed files in this fixture: `ns2.cpp`, `main.cpp`, `ns3.cpp`, `TestNamespaceLookup.py`, `TestNamespace.py`, `ns.cpp`, `Makefile`.

## Integration Points
- Included by sibling C++ sources or configured as module/PCH input so LLDB can import or complete its declarations.

## Risks
- The fixture targets nuanced C++ debug-info behavior; compiler, ABI, or DWARF emission changes can alter LLDB-visible types/values.
- Changing includes or declarations may affect module/PCH construction and type completion in sibling tests.

## Test and Build Signals
- Successful inclusion/import/PCH generation is the baseline build signal.
- Debug info should expose the listed functions/types to LLDB commands or API queries.
