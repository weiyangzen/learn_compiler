# Research: sources/linux/arch/powerpc/lib/checksum_64.S

## Purpose
This is the 64-bit PowerPC checksum backend, implementing fast one's-complement checksum routines and checksum-copy helpers with wider loads and more aggressive loop unrolling than the 32-bit version.

## Important APIs/Data Structures
The exported interfaces are `__csum_partial`, `csum_partial_copy_generic`, and `csum_ipv6_magic`. Internal control relies on exception macros (`srcnr`, `source`, `dstnr`, `dest`) and large 64-byte/128-byte unrolled loops.

## Control Flow
`__csum_partial` clears carry, optionally halfword-aligns the input, then processes data in a scheduled 64-byte loop designed for POWER6/POWER7 `adde` timing. Remaining bytes fall through doubleword, word, halfword, and byte tails, then the function folds 64-bit state back to a 32-bit checksum. `csum_partial_copy_generic` mirrors that structure while interleaving loads, stores, and checksum updates; on fault it unwinds stack state if necessary and returns `0`. `csum_ipv6_magic` sums source and destination addresses, adjusts for endianness when composing length/protocol, and folds to a 16-bit checksum.

## Dependencies
It uses PowerPC64 assembly support from `asm/ppc_asm.h`, exception tables, and architecture endianness/config macros.

## Integration Points
This file is the active checksum implementation when `BITS=64`. The exported routines feed networking checksum callers and generic copy-with-checksum users.

## Risks
Correctness depends on subtle branchless carry propagation, endianness handling in the IPv6 helper, and stack save/restore around the unrolled copy loop. The exception paths must preserve the "return 0 on fault" contract.

## Test/Build Signals
The object is selected by `checksum_$(BITS).o` for 64-bit builds. There is no dedicated selftest in this file, so build confidence comes from symbol export, exception-table annotations, and architecture-wide networking use.
