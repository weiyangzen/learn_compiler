# Research: sources/llvm-project/compiler-rt/lib/asan/weak_symbols.txt

## Purpose
This text file lists ASan symbols that should be treated as weak symbols for relevant builds, especially Darwin-style weak symbol handling.

## Important APIs/Data Structures
The list includes default hook symbols such as `__asan_default_options`, `__asan_default_suppressions`, `__asan_on_error`, shadow setters like `__asan_set_shadow_00` through `__asan_set_shadow_f8`, report-query APIs such as `__asan_get_report_address`, and callback registration such as `__asan_set_error_report_callback`.

## Control Flow
There is no executable control flow. Build logic reads the symbol names and converts them into linker flags or export behavior.

## Dependencies
It depends on CMake helper logic such as `add_weak_symbols("asan" ...)` in nearby build files and on the runtime actually defining or intentionally permitting overrides for these names.

## Integration Points
The ASan tests CMake file appends ASan weak symbol link flags on Apple. Runtime users can provide weak hook overrides without requiring strong symbol replacement.

## Risks
Missing symbols can prevent intended user hooks from working; extra or misspelled symbols can produce linker warnings or ineffective weak binding. The file includes both triple-underscore Darwin-mangled-style and normal double-underscore ASan names.

## Test/Build Signals
Apple builds should generate link flags from this file without unresolved symbol errors, and tests using default options or callbacks should link correctly.
