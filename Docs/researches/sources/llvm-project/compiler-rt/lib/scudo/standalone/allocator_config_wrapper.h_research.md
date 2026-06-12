# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/allocator_config_wrapper.h

## Purpose
This header turns raw Scudo allocator configuration structs into normalized accessor wrappers with defaults and type validation.

## Important APIs/Data Structures
It defines `OPTIONAL_TEMPLATE` and `OPTIONAL_TYPE_TEMPLATE` helper macros, then `BaseConfig<AllocatorConfig>`, `PrimaryConfig<AllocatorConfig>`, `SecondaryConfig<AllocatorConfig>`, and nested `SecondaryConfig::CacheConfig`. These wrappers expose required template aliases and `getNAME` accessors for optional values.

## Control Flow
The wrapper includes `allocator_config.def` multiple times with different macro definitions to generate base, primary, secondary, and cache accessors. Optional values use SFINAE-like type checks (`assertSameType`, `voidAdaptor`) to choose either the config-provided member or a default.

## Dependencies
It depends on Scudo condition variables, internal definitions, secondary allocator declarations, and type traits. It also depends on the macro contract in `allocator_config.def`.

## Integration Points
Primary/secondary allocator templates consume these wrappers rather than raw config structs, allowing configs to omit optional fields safely.

## Risks
Macro-generated templates can produce difficult diagnostics when config members have the wrong type. Required fields must still exist in raw configs.

## Test/Build Signals
Successful instantiation of allocator configs indicates optional defaults, required aliases, cache config accessors, and config value printers compile correctly.
