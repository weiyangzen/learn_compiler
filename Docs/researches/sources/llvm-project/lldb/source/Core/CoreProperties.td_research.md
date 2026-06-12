# Research: sources/llvm-project/lldb/source/Core/CoreProperties.td

## Purpose
`CoreProperties.td` declares TableGen-backed LLDB settings for Core-level subsystems. It defines global module-list symbol/cache settings, debugger UI/formatting/runtime settings, and debug-build-only testing settings that generate property metadata consumed by C++ property accessors.

## Important APIs/Data Structures
- The `modulelist` definition under path `symbols` declares settings for external symbol lookup, background lookup compatibility, automatic symbol download, shared cache binary loading, clang module cache path, debug-info symlink paths, LLDB index cache enablement/path/size/percentage/expiration, and on-demand symbol loading.
- The `debugger` definition under the root path declares prompt, frame/thread/disassembly format strings, terminal dimensions, progress/statusline behavior, source display knobs, REPL/script languages, external editor settings, color/ANSI settings, string escaping, autosuggestions, diagnostics, and DWIM print verbosity.
- The `testing` definition, guarded by `#ifndef NDEBUG`, exposes debug-only settings such as variable-location error injection and safe autoload paths.
- Enum properties reference generated option enum tables such as `g_auto_download_enum_values`, `g_shared_cache_use_enum_values`, `g_show_disassembly_enum_values`, `g_language_enumerators`, `s_stop_show_column_values`, and `g_dwim_print_verbosities`.

## Control Flow
This file is declarative. The build uses TableGen to emit property descriptors and enum indexes. Runtime flow occurs in consumers such as `Debugger.cpp` and module-list code: property collections initialize from the generated descriptor arrays, then typed getters/setters index into those arrays to read defaults and current values.

## Dependencies
It includes `../../include/lldb/Core/PropertiesBase.td`, which supplies the `Property`, type classes, default-value fields, and metadata conventions. Many declared defaults are format strings interpreted by `FormatEntity`, language enums, or command/UI subsystems elsewhere in LLDB.

## Integration Points
`Debugger.cpp` initializes `g_debugger_properties_def` and uses generated enum indexes such as `ePropertyPrompt`, `ePropertyUseColor`, and `ePropertyStatuslineFormat`. Module-list and data-cache code use the `symbols` settings, especially index-cache path and pruning limits. Debug-only `TestingProperties` uses the generated `g_testing_properties_def` array.

## Risks
Property names are user-facing command names, so renames break scripts and settings files. Several defaults are complex `FormatEntity` strings where escaping errors can surface as broken frame/thread/disassembly output. C++ accessors depend on generated enum indexes matching the intended property declarations; inserting or renaming entries requires regenerating and rebuilding all generated property code. The `NotiftVoid` spelling in the definition becomes part of generated identifiers and must stay aligned with C++ uses.

## Test/Build Signals
Build signals come from TableGen generation and compilation of files that include generated property descriptors. Runtime signals include `settings show/set` coverage for debugger and symbols paths, validation of default prompt/frame/thread/disassembly formatting, cache pruning settings tests, and debug-build testing-property coverage when `NDEBUG` is not defined.
