# Research: sources/linux/include/net/netfilter/nf_tables_offload.h

## Purpose
Defines nftables rule-to-flow-offload translation state, match key/mask storage, dependency tracking, flow rule containers, action entry allocation, and helper macros for exact or masked field matches.

## Important APIs/Data Structures
`enum nft_offload_reg_flags` marks register-derived network header, protocol, and transport header dependencies. `struct nft_offload_reg` stores key, length, base, offset, and flags. `struct nft_offload_ctx` carries net, family, register state, dependency type and value, and protocol. `struct nft_flow_key`, `nft_flow_match`, and `nft_flow_rule` mirror flow dissector key/mask and action state. APIs set/update dependencies, create/destroy flow rules, collect stats, commit offload changes, set address type, and check base-chain offload support. Macros `NFT_OFFLOAD_MATCH*` copy values into key/mask structures.

## Control Flow
During offload translation, each expression updates `nft_offload_ctx` registers or dependencies, populates flow key/mask fields, and appends flow actions. A complete nft rule becomes an `nft_flow_rule`, which is committed to devices; stats can later be queried and the rule destroyed.

## Dependencies
Depends on nftables chain/rule structs, flow dissector and flow offload APIs, flow action entries, network namespaces, and expression offload callbacks.

## Integration Points
Connects nftables rule evaluation semantics to hardware/software flow offload drivers through common flow rule objects and base-chain support checks.

## Risks
Offload translation must preserve packet-path semantics; missing dependency updates can offload rules under the wrong protocol or header context. The action array is variable-sized and must not exceed allocated capacity. Match macros depend on exact field offsets and lengths.

## Test/Build Signals
Build signals include offload-capable nft expressions resolving these helpers. Runtime signals include successful flow rule creation, accurate key/mask values, device commit success, stats reporting, and refusal of unsupported chains or expressions.
