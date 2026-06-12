# Research: sources/llvm-project/lldb/include/lldb/Utility/AddressableBits.h

## Purpose

`AddressableBits.h` declares a small metadata holder for the number of significant address bits reported by a remote stub or corefile note.

## Important APIs and Data Structures

- `AddressableBits` stores low-memory and high-memory address bit counts.
- `SetAddressableBits()` sets one shared count or separate low/high counts.
- `SetLowmemAddressableBits()` and `SetHighmemAddressableBits()` update individual fields.
- `GetLowmemAddressableBits()` and `GetHighmemAddressableBits()` expose stored values.
- `AddressableBitToMask()` converts a bit count to an address mask.

## Control Flow

Target setup code records addressability metadata, either as one value for all addresses or separate low/high values. Later address normalization or masking code reads the bit counts and converts them to masks as needed.

## Dependencies

The header depends on LLDB public/forward declarations and fixed-width integer types.

## Integration Points

This class integrates with target/process metadata from remote debugging and corefile ingestion where pointer authentication, tagged addresses, or limited virtual-address widths matter.

## Risks

Zero is the default and must be interpreted carefully by consumers. Mask generation must handle boundary bit counts such as 0 or full address width. Low/high-memory distinction must be preserved on platforms with split addressability.

## Test/Build Signals

Signals include correct mask generation for representative bit counts, stable default construction, and target address handling that strips or preserves high bits according to stored metadata.
