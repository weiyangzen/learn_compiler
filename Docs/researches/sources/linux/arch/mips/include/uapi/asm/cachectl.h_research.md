# Research: sources/linux/arch/mips/include/uapi/asm/cachectl.h

## Purpose
Defines the userspace cache-control flags accepted by MIPS cache-management interfaces. It documents the architectural policy names rather than implementing the calls.

## Important APIs/Data Structures
Prominent macros/constants: `ICACHE`, `DCACHE`, `BCACHE`, `CACHEABLE`, `UNCACHEABLE`.

## Control Flow
Constant definitions only.

## Dependencies
The header has no direct includes in this snapshot, so its dependencies are mostly implicit: compiler support, surrounding include order, and external definitions referenced by its declarations or macros.

## Integration Points
Used by userspace and kernel interfaces related to cache flushing or cacheability control.

## Risks
ABI visible; wrong constants confuse userspace cache-control requests.

## Test/Build Signals
The file is mostly compile-time metadata or macro glue, so validation comes more from successful inclusion and downstream use than from direct unit-style execution.
