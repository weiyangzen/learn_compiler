# Research: sources/llvm-project/bolt/lib/Core/AddressMap.cpp

## Purpose

`AddressMap.cpp` implements BOLT address-map emission and parsing. The maps connect original input addresses or in-memory labels to output addresses, supporting address translation between pre- and post-rewrite binaries.

## Important APIs and Data Structures

- `AddressMap::AddressSectionName` is `.bolt.addr2addr_map`.
- `AddressMap::LabelSectionName` is `.bolt.label2addr_map`.
- `emitAddress()` writes an input address and output label value.
- `emitLabel()` writes a label pointer value and output label value.
- `AddressMap::emit(MCStreamer &, BinaryContext &)` emits link-only map sections.
- `AddressMap::parse(BinaryContext &)` reads map sections back into `Address2AddressMap` and `Label2AddrMap`.

## Control Flow

Emission registers both map sections as read-only allocatable-but-link-only sections. It scans binary functions that require address maps, emits every defined basic-block label into the label map, and emits local-symbol offset mappings into the address map. Parsing looks up the two sections, reads fixed-size pairs using the target code-pointer size and endianness, inserts first-wins address mappings, asserts unique label mappings, and deregisters consumed map sections.

## Dependencies

The file depends on `AddressMap`, `BinaryContext`, `BinaryFunction`, `BinaryBasicBlock`, `BinarySection`, `MCStreamer`, `DataExtractor`, section flags, and target pointer-size/endianness information.

## Integration Points

The map is produced during code emission and consumed when BOLT needs translation from original addresses or labels to rewritten addresses. It integrates with basic-block labels, local symbols, and `BinaryContext` section registration/deregistration.

## Risks

`emitLabel()` serializes a pointer value for an `MCSymbol`; this is meaningful only within the producing process/session that later parses the section. Entry-size assumptions must match pointer size and section contents exactly. Duplicate label entries assert, while duplicate input address entries keep the first output address.

## Test and Build Signals

Build signals include successful compilation with MC and binary-context APIs. Behavioral signals include emitted `.bolt.addr2addr_map` and `.bolt.label2addr_map` sections for functions requiring maps, correct parsing on little/big endian targets, consumed sections being deregistered, and accurate translated addresses in downstream BAT/profile workflows.
