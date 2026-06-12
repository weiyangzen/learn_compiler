# Research: sources/llvm-project/compiler-rt/test/shadowcallstack/CMakeLists.txt

## Purpose
declares CMake build/test plumbing for the `shadowcallstack` test area

## Important APIs/Data Structures
Local functions/classes: `set(...)`, `foreach(...)`, `get_test_cc_for_arch(...)`, `configure_lit_site_cfg(...)`, `list(...)`, `endforeach(...)`, `add_lit_testsuite(...)`.

## Control Flow
Defined entry/helper units include `set(...)`, `foreach(...)`, `get_test_cc_for_arch(...)`, `configure_lit_site_cfg(...)`, `list(...)`, `endforeach(...)`, `add_lit_testsuite(...)`. Execution is mostly linear: configure inputs, invoke the targeted API, then rely on assertions, exit status, or FileCheck patterns.

## Dependencies
ShadowCallStack compiler/runtime support.

## Integration Points
Integration is through the build/test runner that selects this source based on path, suffix, and target features.

## Risks
behavior can change when shared compiler-rt lit defaults or sanitizer options change.

## Test/Build Signals
Source size: 20 lines, 815 bytes. No inline lit directives were found; behavior is driven by the containing lit configuration or included as helper/build input.
