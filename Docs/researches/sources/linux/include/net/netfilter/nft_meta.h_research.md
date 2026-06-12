# Research: sources/linux/include/net/netfilter/nft_meta.h

## Purpose
Defines private state and shared operations for nftables meta get/set expressions that read or update packet, socket, mark, namespace, and tunnel-related metadata.

## Important APIs/Data Structures
`struct nft_meta` stores key, source/destination register, and byte length. Exports `nft_meta_policy`, get/set init and dump functions, get/set evaluators, set destroy and validate functions, and `nft_meta_inner_eval()` for inner tunnel context.

## Control Flow
Netlink initialization chooses a metadata key and register. At packet evaluation, get expressions load metadata into registers, while set expressions write metadata from registers back to packet or associated state. Destroy/validate handle resources and hook restrictions for writable keys.

## Dependencies
Depends on nf_tables expression context, netlink policies, sk_buffs, packet info, registers, and inner tunnel context definitions from the nft core.

## Integration Points
Used by core nftables meta expression types and inner-packet/tunnel expression handling. It bridges rule language metadata keys to kernel packet and namespace fields.

## Risks
Writable metadata keys can affect routing, marks, priority, or security state, so validation must be strict. Length must match the selected key and register size. Inner evaluation must not read outer packet offsets accidentally.

## Test/Build Signals
Runtime signals include correct register values for metadata reads, successful writes for supported keys, rejected invalid set operations, and accurate netlink dumps.
