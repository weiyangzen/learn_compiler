# Research: sources/llvm-project/compiler-rt/test/tsan/CMakeLists.txt

## Purpose
declares CMake build/test plumbing for the `tsan` test area

## Important APIs/Data Structures
Local functions/classes: `set(...)`, `if(...)`, `list(...)`, `endif(...)`, `else(...)`, `darwin_filter_host_archs(...)`, `foreach(...)`, `pythonize_bool(...)`, `string(...)`, `get_test_cc_for_arch(...)`, `configure_lit_site_cfg(...)`, `endforeach(...)`, `continue(...)`, `list_intersect(...)`, `get_test_cflags_for_apple_platform(...)`, `get_capitalized_apple_platform(...)`.

## Control Flow
Defined entry/helper units include `set(...)`, `if(...)`, `list(...)`, `endif(...)`, `else(...)`, `darwin_filter_host_archs(...)`, `foreach(...)`, `pythonize_bool(...)`, `string(...)`, `get_test_cc_for_arch(...)`. Execution is mostly linear: configure inputs, invoke the targeted API, then rely on assertions, exit status, or FileCheck patterns.

## Dependencies
ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Expected output is coupled to FileCheck labels in the file.

## Risks
fragile diagnostic text or stderr/stdout matching.

## Test/Build Signals
Source size: 142 lines, 5286 bytes. No inline lit directives were found; behavior is driven by the containing lit configuration or included as helper/build input.
