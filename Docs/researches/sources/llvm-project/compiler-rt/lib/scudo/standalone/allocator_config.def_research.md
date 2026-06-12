# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/allocator_config.def

## Purpose
This macro definition file declares the complete configurable surface for Scudo allocator template configurations.

## Important APIs/Data Structures
It defines macro hooks for base, primary, secondary, and secondary-cache required or optional fields: `TSDRegistryT`, `PrimaryT`, `SecondaryT`, `MaySupportMemoryTagging`, quarantine/type-mismatch flags, primary size-class/region/group/release settings, compact pointer settings, condition-variable type, secondary cache type, guard pages, cache entry limits, quarantine size, and release intervals.

## Control Flow
The file first supplies no-op defaults for all macro hooks, invokes them for each supported setting, then undefines the hooks. Including files redefine selected macros to generate wrapper code, accessors, or documentation.

## Dependencies
It relies on including context to define Scudo types like `uptr`, `s32`, `ConditionVariableDummy`, and platform macros such as `SCUDO_FUCHSIA`.

## Integration Points
`allocator_config_wrapper.h` includes this file multiple times to synthesize required aliases, optional accessors, and config string printers.

## Risks
Because it is multi-include macro code, ordering and cleanup are critical. Adding a setting requires updating all consumers that redefine these macros.

## Test/Build Signals
Successful compilation of Scudo configurations signals that required fields are present and optional defaults are generated consistently.
