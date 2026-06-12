# Research: sources/linux/arch/mips/include/asm/wbflush.h

## Purpose
Defines the write-buffer flush hook used on MIPS systems that need explicit ordering after MMIO writes. It provides both the callable setup hook and the inline `wbflush` access pattern.

## Important APIs/Data Structures
Callable surface: `wbflush_setup`. Prominent macros/constants: `wbflush`, `wbflush_setup`.

## Control Flow
Mostly macro and function-pointer style usage; actual flush behavior depends on platform setup performed elsewhere.

## Dependencies
The header has no direct includes in this snapshot, so its dependencies are mostly implicit: compiler support, surrounding include order, and external definitions referenced by its declarations or macros.

## Integration Points
Used by low-level IO code and platform setup that needs deterministic visibility of posted writes.

## Risks
Ordering failures show up as device programming races, often only on specific older hardware.

## Test/Build Signals
Build behavior depends on `CONFIG_CPU_HAS_WB`. Extern or inline entry points exposed here include `wbflush_setup`.
