# Research: sources/linux/net/sched/act_ife.c

## Purpose
This file implements the Inter-FE (`ife`) tc action, encoding selected skb metadata into an outer Ethernet/IFE header or decoding received IFE metadata back into skb fields.

## Important APIs/Data Structures
- `tcf_ife_act()` dispatches encode or decode mode.
- `tcf_ife_init()` parses action attributes and metadata lists.
- `struct tcf_meta_ops` plugins encode/decode individual metadata types.
- `register_ife_op()` and `unregister_ife_op()` maintain the global metadata operation list.
- Helper exports support u16/u32 metadata allocation, validation, encoding, dumping, and release.
- `act_ife_ops` registers kind `"ife"`.

## Control Flow
Metadata ops are registered in a protected list and module refs are taken when metadata is installed. Initialization validates encode/decode flags, optionally loads metadata modules, creates/replaces the action, sets outer Ethernet fields for encode mode, populates a metadata allow/use list, and swaps params with RCU cleanup. Encoding computes required metadata length, drops on configured shot or MTU exceed, pushes an IFE header, invokes each metadata encoder, and sets outer Ethernet addresses/type. Decoding parses the IFE header and TLVs, dispatches known metadata IDs to decoder ops, counts unknown metadata as overlimit, restores protocol, and returns the configured action.

## Dependencies
The file depends on tc action core, netlink attributes, Ethernet helpers, `net/ife.h` encode/decode helpers, module loading, RCU, and metadata provider modules.

## Integration Points
Kconfig builds it through `CONFIG_NET_ACT_IFE`; metadata providers are separate `NET_IFE_*` modules. It allows distributed tc metadata transport across devices or forwarding elements.

## Risks
Metadata module lifetime and RCU cleanup must be balanced. Encoding can exceed MTU on egress. Decode rejects malformed TLVs. A source-level concern is that the export-symbol lines for register/unregister appear swapped relative to the function names.

## Test/Build Signals
Build with `CONFIG_NET_ACT_IFE` and metadata modules. Tests should cover encode/decode, all metadata providers, allow-list and allow-all behavior, module autoload, malformed TLVs, MTU exceed drops, dump output, and cleanup refs.
