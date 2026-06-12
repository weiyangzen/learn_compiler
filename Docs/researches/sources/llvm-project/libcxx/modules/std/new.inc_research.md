# Research: sources/llvm-project/libcxx/modules/std/new.inc

## Purpose
This module fragment contributes dynamic allocation, new-handler, nothrow, alignment, and operator new/delete exports to the named `std` module. It does not implement the facility; it re-exports names already declared by the corresponding libc++ headers so importers see the expected standard surface.

## Important APIs/Data Structures
The exported API surface in this fragment includes: `bad_alloc`, `bad_array_new_length`, `destroying_delete`, `destroying_delete_t`, `align_val_t`, `nothrow`, `nothrow_t`, `get_new_handler`, `new_handler`, `set_new_handler`, `launder`, `hardware_constructive_interference_size`, `hardware_destructive_interference_size`, `operator new`, `operator delete`, `operator new[]`, `operator delete[]`.

## Control Flow
During module generation, the fragment is textually included inside the `std` module declaration; preprocessor feature gates decide which `using` declarations become part of the exported namespace. There is no runtime control flow.

## Dependencies
The fragment depends on the matching libc++ header declarations being available before these `using` declarations are processed. Conditional exports are controlled by `_LIBCPP_STD_VER`.

## Integration Points
It integrates with libc++'s named-module assembly for `std`; consumers that write `import std;` rely on this fragment to expose the same names that traditional includes expose for this header family.

## Risks
The main risk is export/header drift: a name can be implemented in headers but omitted from the module, exported under the wrong standard-version gate, or exposed when the underlying configuration disables the facility. Disabled placeholder blocks also need tracking so future implementation work does not silently remain unexported.

## Test/Build Signals
Useful signals are libc++ module builds, `import std;` smoke tests for this header family, feature-macro configuration builds, and conformance tests that use these names through module import rather than textual inclusion.
