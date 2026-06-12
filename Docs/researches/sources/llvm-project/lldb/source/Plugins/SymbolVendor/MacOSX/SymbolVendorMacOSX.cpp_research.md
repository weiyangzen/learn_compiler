# Research: sources/llvm-project/lldb/source/Plugins/SymbolVendor/MacOSX/SymbolVendorMacOSX.cpp

## Purpose
Implements the Mach-O/dSYM symbol vendor. It locates a matching dSYM for Mach-O modules, validates UUIDs, imports dSYM source remappings, and falls back to using the module's original object file when no valid dSYM is available.

## Important APIs/data structures
`SymbolVendorMacOSX` registers as plugin `macosx`. `UUIDsMatch` validates dSYM object identity and emits warnings. `CreateInstance` uses `ObjectFileMachO`, `ModuleSpec`, `PluginManager::LocateExecutableSymbolFile`, `ObjectFile::FindPlugin`, `XMLDocument`, `ApplePropertyList`, and `SourceMappingList`.

## Control flow
Creation exits unless the module has a Mach-O object file. It honors an explicit symbol file, otherwise asks symbol locators for a dSYM unless the object is a `.o` object file. If a dSYM object opens and its UUID matches, it records the symbol file, optionally parses `Contents/Resources/<UUID>.plist` for source remappings, adds the dSYM representation, and returns. If dSYM lookup fails or UUID mismatches, it adds the original object file as the symbol representation.

## Dependencies
Depends on LLDB module/object/section APIs, Mach-O object-file plugin, symbol locators, target debug search paths, host filesystem, XML/plist support, stream/timer utilities, and C string/path handling.

## Integration points
Consumes dSYM paths from symbol locator plugins, updates module source mappings, and feeds the dSYM or original object file to symbol-file plugins.

## Risks
UUID mismatch produces warnings and fallback behavior. XML support may be disabled, preventing source remapping import. The source-remapping version logic must match Apple's dSYM plist conventions. Explicit symbol files are treated as mandatory candidates but still require UUID validation.

## Test/build signals
Tests should cover explicit dSYM paths, locator-provided dSYMs, UUID mismatch warnings, object-file early skip for `.o`, plist remapping versions 1/2/3, and fallback to the original Mach-O.
