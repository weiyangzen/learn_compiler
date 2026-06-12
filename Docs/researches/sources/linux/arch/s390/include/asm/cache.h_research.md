# Research: sources/linux/arch/s390/include/asm/cache.h

## Purpose
Publishes s390 cacheline sizing and cache-related attributes such as `__read_mostly`. Its role is to let generic code and drivers lay out data with architecture-appropriate alignment.

## Important APIs/Data Structures
- `__ARCH_S390_CACHE_H`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `L1_CACHE_BYTES`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `L1_CACHE_SHIFT`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `NET_SKB_PAD`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `__read_mostly`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- No direct includes; the file is largely self-contained and intended to be included from already-prepared compilation units.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is purely through inclusion: other compilation units include this header to pick up architecture constants or build annotations.

## Risks
- Small headers like this are easy to treat as trivial, but they still encode architecture assumptions that propagate widely.
- If a macro expands differently than callers expect, failures can appear far from the definition site.
- Coverage is usually indirect through the subsystems that include the header.

## Test/Build Signals
Compile-time signal is the macro surface, especially `__ARCH_S390_CACHE_H`, `L1_CACHE_BYTES`, `L1_CACHE_SHIFT`, `NET_SKB_PAD`. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
