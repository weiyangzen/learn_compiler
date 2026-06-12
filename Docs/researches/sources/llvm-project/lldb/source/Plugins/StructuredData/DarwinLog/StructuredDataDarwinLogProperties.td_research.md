# Research: sources/llvm-project/lldb/source/Plugins/StructuredData/DarwinLog/StructuredDataDarwinLogProperties.td

## Purpose
Defines TableGen-backed global settings for the DarwinLog structured data plugin. These settings control whether Darwin log collection is automatically enabled and which command options are applied during auto-enable.

## Important APIs/data structures
The file includes `PropertiesBase.td` and defines a `darwinlog` property set at path `plugin.structured-data.darwin-log`. It declares `EnableOnStartup`, a global Boolean defaulting to false, and `AutoEnableOptions`, a global String defaulting to empty. Generated outputs include property definitions and enum entries consumed by `StructuredDataDarwinLog.cpp`.

## Control flow
During the build, TableGen transforms this file into `StructuredDataDarwinLogProperties.inc` and `StructuredDataDarwinLogPropertiesEnum.inc`. At runtime, `StructuredDataDarwinLogProperties` initializes an `OptionValueProperties` collection from those generated definitions. `FilterLaunchInfo`, `ModulesDidLoad`, and auto-enable parsing consult these settings.

## Dependencies
The file depends on LLDB's property TableGen schema from `include/lldb/Core/PropertiesBase.td`. It is consumed by the DarwinLog C++ implementation through generated includes.

## Integration points
`enable-on-startup` integrates with process launch and attach auto-enable behavior. `auto-enable-options` integrates with `ParseAutoEnableOptions` and `RunEnableCommand`, allowing a settings string to be interpreted as arguments to `plugin structured-data darwin-log enable`.

## Risks
The options string is parsed later through command option machinery, so invalid or stale option text causes auto-enable failure at runtime rather than at settings assignment time. Because both properties are global, they can affect every newly launched or attached process under a debugger.

## Test/build signals
The primary build signal is successful TableGen generation of the DarwinLog property definition and enum headers. Runtime validation should confirm that `settings show plugin.structured-data.darwin-log.enable-on-startup` and `auto-enable-options` exist, retain values, and affect launch filtering and automatic enablement.
