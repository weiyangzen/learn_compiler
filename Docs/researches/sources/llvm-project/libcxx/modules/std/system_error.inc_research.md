# Research: sources/llvm-project/libcxx/modules/std/system_error.inc

## Purpose
This module fragment contributes error_code, error_condition, categories, enums, and system_error exports to the named `std` module. It does not implement the facility; it re-exports names already declared by the corresponding libc++ headers so importers see the expected standard surface.

## Important APIs/Data Structures
The exported API surface in this fragment includes: `error_category`, `generic_category`, `system_category`, `error_code`, `error_condition`, `system_error`, `is_error_code_enum`, `is_error_condition_enum`, `errc`, `make_error_code`, `operator<<`, `make_error_condition`, `operator==`, `operator<=>`, `hash`, `is_error_code_enum_v`, `is_error_condition_enum_v`.

## Control Flow
During module generation, the fragment is textually included inside the `std` module declaration; preprocessor feature gates decide which `using` declarations become part of the exported namespace. There is no runtime control flow.

## Dependencies
The fragment depends on the matching libc++ header declarations being available before these `using` declarations are processed. Conditional exports are controlled by no feature macro gates in this fragment.

## Integration Points
It integrates with libc++'s named-module assembly for `std`; consumers that write `import std;` rely on this fragment to expose the same names that traditional includes expose for this header family.

## Risks
The main risk is export/header drift: a name can be implemented in headers but omitted from the module, exported under the wrong standard-version gate, or exposed when the underlying configuration disables the facility. Disabled placeholder blocks also need tracking so future implementation work does not silently remain unexported.

## Test/Build Signals
Useful signals are libc++ module builds, `import std;` smoke tests for this header family, feature-macro configuration builds, and conformance tests that use these names through module import rather than textual inclusion.
