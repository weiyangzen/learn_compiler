# Research: sources/linux/tools/testing/memblock/linux/kmemleak.h

## Purpose
Stubs kmemleak APIs used by memblock code so the simulator can build without kernel kmemleak infrastructure.

## Important APIs/data structures
Defines no-op inline functions `kmemleak_free_part_phys()`, `kmemleak_alloc_phys()`, and `dump_stack()`.

## Control flow
All functions return immediately with no side effects.

## Dependencies
Requires types such as `phys_addr_t`, `size_t`, and `gfp_t` from surrounding simulator headers.

## Integration points
Included by production memblock code through normal Linux header names during user-space simulator compilation.

## Risks
The simulator cannot validate kmemleak registration behavior. If memblock begins depending on side effects from these functions, the simulator will miss them.

## Test/build signals
Build success demonstrates API coverage; runtime tests do not inspect kmemleak behavior.
