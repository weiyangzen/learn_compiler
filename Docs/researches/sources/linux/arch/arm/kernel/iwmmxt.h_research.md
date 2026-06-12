# Research: sources/linux/arch/arm/kernel/iwmmxt.h

## Purpose
Defines assembler macros and register aliases for encoding iWMMXt load/store and control-register accesses.

## Important APIs/Data Structures
Provides `.set` aliases for `wR*` and control registers, plus macros `wldrd`, `wldrw`, `wstrd`, `wstrw`, and Clang-only `tmrc`/`tmcr` helpers with `wCon`.

## Control Flow
There is no runtime flow in the header. Its macros expand into raw `.inst` encodings used by `iwmmxt.S`.

## Dependencies
Depends on assembly-time inclusion in ARM assembler sources and, for the fallback control-register helpers, Clang-specific assembly constraints.

## Integration Points
Used exclusively by `iwmmxt.S` to keep opaque iWMMXt instruction encodings readable and centralized.

## Risks
Any encoding mistake here affects every iWMMXt save/restore operation and is hard to diagnose because the file emits raw instructions directly.

## Test/Build Signals
Build success confirms the assembler accepts the macro expansions. Runtime confidence comes from functioning iWMMXt context switching.
