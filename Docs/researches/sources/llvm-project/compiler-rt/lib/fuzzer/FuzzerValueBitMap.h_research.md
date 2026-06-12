# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerValueBitMap.h

## Purpose
Defines a compact aligned bitmap used for value-profile feature tracking.

## Important APIs and Data Structures
`ValueBitMap` has `kMapSizeInBits = 1 << 16`, `kMapPrimeMod = 65371`, machine-word-sized storage, `Reset`, `AddValue`, `AddValueModPrime`, `Get`, `SizeInBits`, and `ForEach`.

## Control Flow
`AddValue` hashes an input value modulo bitmap size, sets the corresponding bit, and reports whether it was newly set. `ForEach` scans nonzero words and invokes a callback for each set bit index.

## Dependencies
Depends on `FuzzerPlatform.h` for attributes/alignment and standard integer types.

## Integration Points
Owned by `TracePC`, reset before each input, populated by comparison/indirect-call/memcmp value profiles, and emitted as features during `TracePC::CollectFeatures`.

## Risks
The bitmap intentionally allows collisions. Feature precision depends on hash distribution and mask settings. The 512-byte alignment may matter for performance and should not be casually removed.

## Test and Build Signals
Tests should verify reset, duplicate insertion return values, iteration over set bits, and integration with value-profile feature collection.
