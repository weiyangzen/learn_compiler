# Research: sources/linux/net/netfilter/nft_byteorder.c

## Purpose
`nft_byteorder.c` implements the nftables `byteorder` expression, converting register values between network and host byte order for 16-, 32-, and 64-bit elements.

## Important APIs/Data Structures
- `struct nft_byteorder` stores source/destination registers, operation, total length, and element size.
- `nft_byteorder_eval()` performs NTOH or HTON conversion loops for element sizes 2, 4, and 8.
- `nft_byteorder_ops` and `nft_byteorder_type` expose the expression to nftables.

## Control Flow
Init requires source register, destination register, length, element size, and operation attributes. It accepts only `NFT_BYTEORDER_NTOH` or `NFT_BYTEORDER_HTON`, and only element sizes 2, 4, or 8. It validates load/store register ranges for the requested total length. Evaluation casts register data to the right width and converts each element into the destination register.

## Dependencies
The file uses nftables register parsing and dump helpers, endian conversion helpers, and 64-bit register load/store helpers from nftables core.

## Integration Points
The expression type is part of the core built-in expression registration list. `nf_tables_core.c` can call `nft_byteorder_eval()` through its direct-call retpoline mitigation table.

## Risks
Length should be a multiple of the element size for complete conversion; the evaluator loops over integer division. Invalid size or operation is rejected at init. Register load/store validation is the main guard against overrunning nft register data.

## Test/Build Signals
Tests should cover 16/32/64-bit HTON and NTOH conversions, invalid sizes and operations, dump round-trips, and register length validation. Build is tied to nftables core expression support.
