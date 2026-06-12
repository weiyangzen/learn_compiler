# Research: sources/llvm-project/lldb/source/Plugins/SymbolLocator/Debuginfod/SymbolLocatorDebuginfodProperties.td

## Purpose
Defines settings for the Debuginfod symbol locator.

## Important APIs/data structures
Defines `ServerURLs` as an array of strings, `SymbolCachePath` as a string, and `Timeout` as an unsigned integer. The settings live at `plugin.symbol-locator.debuginfod`.

## Control flow
TableGen emits property definition, enum, and JSON artifacts. The C++ plugin initializes defaults from Debuginfod environment behavior, then serves debugger setting queries from the generated schema.

## Dependencies
Includes `PropertiesBase.td` and depends on LLDB TableGen targets in the local CMake file.

## Integration points
`server-urls` maps to Debuginfod URL order, `cache-path` controls artifact cache location, and `timeout` controls request duration. These settings are registered globally by `DebuggerInitialize`.

## Risks
Descriptions must remain synchronized with LLVM Debuginfod defaults such as `DEBUGINFOD_URLS` and `DEBUGINFOD_TIMEOUT`. Type mismatches would break setting parsing.

## Test/build signals
Build should generate `.inc` and `.json` artifacts. Tests should validate setting names, defaults, and user override parsing.
