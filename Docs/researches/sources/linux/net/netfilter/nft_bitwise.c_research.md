# Research: sources/linux/net/netfilter/nft_bitwise.c

## Purpose
`nft_bitwise.c` implements the nftables `bitwise` expression. It transforms register data through mask/xor, left shift, right shift, and boolean and/or/xor operations, provides dump/init support, and offers limited hardware offload for mask-only operations.

## Important APIs/Data Structures
- `struct nft_bitwise` stores source/destination registers, optional second source register, op, length, mask/xor/data constants.
- `nft_bitwise_eval()` dispatches to operation-specific helpers.
- `nft_bitwise_ops` is the generic expression ops table.
- `nft_bitwise_fast_ops` is selected for 32-bit mask/xor operations and is inlined by `nf_tables_core.c`.
- `nft_bitwise_select_ops()` chooses fast or generic ops from netlink attributes.

## Control Flow
Initialization validates length and register load/store constraints, parses the operation, then validates the required attributes for that operation. Mask/xor requires mask and xor data and forbids data/sreg2. Shifts require a nonzero shift below 32 bits. Boolean ops require exactly one of immediate data or a second source register. Evaluation applies the selected operation across the number of 32-bit words covering `len`.

## Dependencies
The file depends on nftables register parsing, `nft_data_init()`/dump/release helpers, nftables core fast-expression structures, and offload context from `nf_tables_offload.h`.

## Integration Points
The expression type is registered by the nftables core built-in type list. The fast ops are recognized directly by `nft_do_chain()`. Offload updates `ctx->regs[dreg].mask` only when the operation is mask/xor with zero xor, same source/destination, and matching register length.

## Risks
Shift helpers assume shift values between 1 and 31, enforced during init. Boolean immediate length handling must match register length. Offload intentionally rejects operations that cannot be represented as a mask in flow dissector state. The generic init path releases mask data if xor parsing fails.

## Test/Build Signals
Tests should cover all six operations, invalid attribute combinations, boundary lengths, register-to-register boolean ops, fast selection for 32-bit mask/xor, dump round-trips, and offload acceptance/rejection for mask-only versus other operations.
