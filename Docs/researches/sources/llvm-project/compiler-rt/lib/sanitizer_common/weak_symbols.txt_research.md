# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/weak_symbols.txt

## Purpose
This text file lists sanitizer_common weak symbols that may be exported or referenced weakly by sanitizer runtimes.

## Important APIs/Data Structures
Entries include sanitizer hook and symbolizer names such as `___sanitizer_malloc_hook`, `___sanitizer_free_hook`, `___sanitizer_report_error_summary`, symbolization callbacks, sandbox notification hooks, and `__dyld_get_dyld_header`.

## Control Flow
There is no runtime control flow in the file. Build/link scripts consume the symbol list to configure weak symbol handling.

## Dependencies
It depends on the surrounding compiler-rt build system interpreting the plain-text symbol names correctly for the target object/linker format.

## Integration Points
The listed symbols connect sanitizer runtimes with optional user hooks, external symbolizer integration, and Darwin dynamic loader support.

## Risks
Adding, removing, or misspelling entries can change ABI/link behavior. Leading underscores are target-specific and must match compiler-rt symbol naming conventions.

## Test/Build Signals
Build success and correct weak linkage of sanitizer runtimes are the primary signals; this file has no direct unit-test behavior.
