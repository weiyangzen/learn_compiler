# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/allocator_config.h

## Purpose
This header defines Scudo standalone allocator configurations for default, Android, Fuchsia, Trusty, and optional custom builds.

## Important APIs/Data Structures
It declares `DefaultConfig`, `AndroidConfig`, `FuchsiaConfig`, and `TrustyConfig`, each with base flags, `TSDRegistryT`, nested `Primary` and `Secondary` structs, primary allocator aliases (`SizeClassAllocator32` or `SizeClassAllocator64`), secondary allocator aliases, size class maps, region/group sizes, compact pointer configuration, cache sizes, quarantine sizes, and release intervals. It aliases `Config` to the platform-appropriate configuration unless a custom config is supplied.

## Control Flow
Preprocessor guards select custom config inclusion, primary32 versus primary64 fields, platform-specific config availability, and final `Config` typedef based on `SCUDO_ANDROID`, `SCUDO_FUCHSIA`, and `SCUDO_TRUSTY`.

## Dependencies
It depends on Scudo allocator components including combined allocator, flags, primary/secondary allocators, size class maps, TSD registries, condition variables, and platform macros.

## Integration Points
Allocator instantiations include this header to bind runtime policy to template parameters for primary, secondary, cache, and TSD behavior.

## Risks
Small numeric changes can have large memory-layout, fragmentation, and performance effects. Platform guards must stay aligned with supported VMA/address-space constraints.

## Test/Build Signals
Successful builds for each target config and allocator tests under those configs signal that all required config fields and aliases are coherent.
