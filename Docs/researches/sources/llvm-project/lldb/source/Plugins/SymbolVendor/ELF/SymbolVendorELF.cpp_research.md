# Research: sources/llvm-project/lldb/source/Plugins/SymbolVendor/ELF/SymbolVendorELF.cpp

## Purpose
Implements the ELF symbol vendor, which locates external debug information for ELF modules and grafts relevant DWARF/debug sections into the module's unified section list.

## Important APIs/data structures
`SymbolVendorELF` registers as plugin `ELF`. `IsDwpSymbolFile` identifies DWP files by creating an ELF object file and checking for `eSectionTypeDWARFDebugCuIndex`. `CreateInstance` uses `ObjectFileELF`, `ModuleSpec`, `PluginManager` symbol locator callbacks, `ObjectFile::FindPlugin`, and section replacement/addition.

## Control flow
Creation exits unless the module has an ELF object file, a UUID, and no embedded `.debug_info`. It starts with an explicit symbol-file spec or `.gnu_debuglink`, asks symbol locators for a symbol file, and if the result is missing or is DWP, asks for an unstripped executable object file. It opens the selected file as debug info, marks it `eTypeDebugInfo`, copies a fixed set of DWARF/ELF symbol sections into the module section list, adds the representation, and returns the vendor.

## Dependencies
Depends on the ELF object-file plugin, LLDB module/object/section APIs, target default debug paths, plugin manager symbol locator APIs, host filesystem, and timer utilities.

## Integration points
Consumes results from SymbolLocator plugins and feeds external debug sections to downstream symbol-file plugins, especially DWARF readers.

## Risks
The vendor returns null if the main object already has debug info, so mixed embedded/external cases need care. DWP files trigger unstripped-object lookup because they are not directly used as the main symbol file here. Section-list mutation must stay in sync with DWARF section types LLDB supports.

## Test/build signals
Tests should cover stripped ELF with `.gnu_debuglink`, build-id external debug files, DWP detection, unstripped binary fallback, section replacement, missing UUID, and embedded-debug early exit.
