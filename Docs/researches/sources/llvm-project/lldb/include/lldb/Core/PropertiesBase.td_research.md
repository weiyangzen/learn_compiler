# Research: sources/llvm-project/lldb/include/lldb/Core/PropertiesBase.td

## Purpose
`PropertiesBase.td` defines TableGen base classes used to describe LLDB properties/settings. It provides reusable fields for name, type, descriptions, global scope, defaults, enum values, and container element types.

## Important APIs/Data Structures
`Property<name, type>` defines `Name`, `Type`, `Definition`, and `Path`. Mixins include `Desc`, `Global`, `DefaultTrue`, `DefaultFalse`, `DefaultStringValue`, `DefaultEnumValue`, `DefaultUnsignedValue`, `EnumValues`, and `ElementType`.

## Control Flow
Property `.td` files inherit from these classes to attach metadata. TableGen consumes the records and generates setting definitions or related C++ data. Defaults mark both value and presence bits so generated code can distinguish unset from explicit default metadata.

## Dependencies
This file is TableGen syntax and does not include C++ headers. It depends on the surrounding LLDB TableGen generation pipeline.

## Integration Points
Core settings such as module-list properties and plugin settings can be described through generated property records based on these classes.

## Risks
Changing field names or presence bits affects every generated property consumer. `DefaultTrue`/`DefaultFalse` set both unsigned and boolean default flags, so generated code must interpret them consistently.

## Test/Build Signals
Build signals are TableGen generation errors or changed generated settings code. Tests should verify generated properties expose descriptions, global flags, defaults, enum values, and element types as intended.
