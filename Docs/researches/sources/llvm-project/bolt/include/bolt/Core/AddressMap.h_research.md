# Research: sources/llvm-project/bolt/include/bolt/Core/AddressMap.h

## Purpose
`AddressMap` records mappings from input binary entities to output addresses. BOLT uses it when updating debug information and BOLT address translation data after code and data have been emitted and linked.

## Important APIs/Data Structures
The class contains two static section names, `AddressSectionName` and `LabelSectionName`, used for emitted mapping sections. `Addr2AddrMapTy` is an `std::unordered_multimap<uint64_t, uint64_t>` that supports one input address mapping to multiple output addresses. `Label2AddrMapTy` is a `DenseMap<const MCSymbol *, uint64_t>` for output addresses of labels, especially temporary symbols not otherwise updated by the linker.

Public APIs are `emit(MCStreamer &, BinaryContext &)`, `parse(BinaryContext &)`, `lookup(uint64_t)`, `lookup(const MCSymbol *)`, and `lookupAll(uint64_t)`.

## Control Flow
The expected flow is emit then parse. During object emission, `emit` writes mapping records pairing input addresses or labels with output symbols. After linking/JITLink resolves those records, `parse` reads the generated mapping data into an `AddressMap`. Consumers query one address with `lookup`, one label with `lookup`, or all output addresses for an input address with `lookupAll`.

## Dependencies
The file depends on LLVM MC symbols and streamer infrastructure (`MCSymbol`, `MCStreamer`), `DenseMap` through included LLVM headers, `std::optional`, and `std::unordered_map`. It references `BinaryContext` for access to BOLT binary state and generated sections.

## Integration Points
`BinaryContext` stores an optional `AddressMap` as its input-output address map and exposes `hasIOAddressMap`, `setIOAddressMap`, and `getIOAddressMap`. `BinaryFunction` address translation and debug rewriting can use this map to recover output addresses for original code locations and labels.

## Risks
Address mappings are one-to-many, so callers using single-result `lookup(uint64_t)` may ignore additional valid output locations. Label lookup is pointer-based, so symbol identity must remain stable. The map is only meaningful after the emitted mapping sections have been resolved and parsed successfully.

## Test/Build Signals
Build coverage comes from compiling users of `AddressMap::emit` and `AddressMap::parse`. Runtime validation should check that emitted objects contain the expected address/label sections and that debug or BAT rewriting can translate input addresses after BOLT output generation.
