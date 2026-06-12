# Research: sources/gcc/libstdc++-v3/config/cpu/aarch64/opt/bits/opt_random.h

## Purpose
Provides the aarch64-specific include slot for `<bits/opt_random.h>` without adding any target override logic. It exists so the architecture can opt in to a distinct file path even when no `std::random` specialization is currently needed.

## Important APIs/Data Structures
Exports only the include guard and namespace/version scaffolding expected by internal random headers. It defines no functions, types, or macros beyond the guard.

## Control Flow
The file enters the `std` namespace/version block and exits immediately. Selection is purely by include path during target-specific header resolution.

## Dependencies
Depends on the surrounding libstdc++ namespace/version macros being defined by earlier includes.

## Integration Points
Acts as a target hook point for `<random>` internals. Build machinery can substitute this aarch64 path without changing higher-level includes.

## Risks
The main risk is silent staleness: consumers may assume aarch64 has tuned random code here when it currently does not. Any future specialization must preserve namespace/version structure.

## Test/Build Signals
Build signal: compiled only when the aarch64 optimized random header path is selected. Test signal: no direct runtime behavior; any signal comes from successful `<random>` builds on aarch64 targets.
