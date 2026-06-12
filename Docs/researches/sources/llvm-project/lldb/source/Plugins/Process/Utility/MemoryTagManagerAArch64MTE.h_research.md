# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/MemoryTagManagerAArch64MTE.h

## Purpose
`MemoryTagManagerAArch64MTE.h` declares the AArch64 MTE implementation of LLDB's `MemoryTagManager` abstraction.

## Important APIs/data structures
`MemoryTagManagerAArch64MTE` overrides logical-tag extraction, tag-bit removal, address diffing, granule and tag size queries, tagged-range construction, tag packing/unpacking, core-file segment unpacking, and tag repetition.

## Control flow
The class exposes an immutable policy object: callers hand it addresses, ranges, raw tag bytes, memory-region lists, or core-reader callbacks, and receive either transformed tags/ranges or `llvm::Error`.

## Dependencies
It depends on `lldb/Target/MemoryTagManager.h` and LLVM error types through inherited signatures.

## Integration points
Target and process memory APIs use this subclass when an AArch64 target advertises MTE allocation tags.

## Risks
The interface assumes callers already obtained trustworthy memory-region data and core segment metadata. Misusing untagged addresses where tagged ones are expected can hide bugs.

## Test/build signals
Header coverage comes from building the MTE implementation. Unit tests should validate each override through the base `MemoryTagManager` interface.
