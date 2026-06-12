# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/PDB/SymbolFilePDBProperties.td

## Purpose
Defines the LLDB setting schema for the PDB symbol-file plugin. It exposes the `plugin.symbol-file.pdb.reader` property used to choose default, DIA, or native PDB reader behavior.

## Important APIs/data structures
The TableGen definition uses `Property<"reader", "Enum">`, `DefaultEnumValue<"ePDBReaderDefault">`, and `EnumValues<"OptionEnumValues(g_pdb_reader_enums)">`. The generated property definitions and enum indexes are included by `SymbolFilePDB.cpp`.

## Control flow
At build time, LLDB TableGen emits property definition and enum include files. At runtime, `PluginProperties` initializes an `OptionValueProperties` collection from those generated definitions, and reader selection queries the generated property index.

## Dependencies
Includes `PropertiesBase.td` and depends on the C++ enum table `g_pdb_reader_enums` in `SymbolFilePDB.cpp`. The setting path is `plugin.symbol-file.pdb`.

## Integration points
The property is registered through `PluginManager::CreateSettingForSymbolFilePlugin` during debugger initialization. Users and tests can change it through LLDB settings to force native or DIA PDB handling.

## Risks
The description says DIA is used by default if available, while C++ logic also considers `LLDB_USE_NATIVE_PDB_READER`; keeping text and behavior synchronized matters. Enum names in this file must remain aligned with the C++ enum constants.

## Test/build signals
Build should generate `SymbolFilePDBProperties.inc` and `SymbolFilePDBPropertiesEnum.inc`. Tests should verify setting parsing for `default`, `dia`, and `native`, and behavior when DIA is unavailable.
