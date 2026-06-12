# Research: sources/linux/drivers/net/ethernet/netronome/nfp/ccm.h

## Purpose
This header defines the common control-message firmware ABI and driver API used by NFP apps. It provides message types, header layout, tag/type helpers, mailbox TLV constants, the `struct nfp_ccm` implementation state, and prototypes for direct control-channel and mailbox communication.

## Important APIs and Data Structures
`enum nfp_ccm_type` defines request types for BPF map operations/events and crypto operations. Replies are represented by setting `NFP_CCM_TYPE_REPLY_BIT` via `__NFP_CCM_REPLY(req)`.

`struct nfp_ccm_hdr` is the common 4-byte message header containing type, ABI version, and big-endian 16-bit tag, with a raw big-endian overlay.

Inline helpers `nfp_ccm_get_type()`, `__nfp_ccm_get_tag()`, and `nfp_ccm_get_tag()` read header fields from skb data.

Mailbox TLV constants (`NFP_NET_MBOX_TLV_TYPE`, `NFP_NET_MBOX_TLV_LEN`) and `enum nfp_ccm_mbox_tlv_type` define the control mailbox TLV framing used by the mailbox APIs.

`struct nfp_ccm` stores app pointer, tag allocator bitmap/cursors, reply skb queue, and wait queue.

Function prototypes cover direct CCM (`nfp_ccm_init()`, `nfp_ccm_clean()`, `nfp_ccm_rx()`, `nfp_ccm_communicate()`) and mailbox CCM (`nfp_ccm_mbox_alloc()`, `free()`, `init()`, `clean()`, `fits()`, message allocation, communicate, and post).

## Control Flow
The header has no executable flow beyond inline skb header access. Its ABI establishes that callers allocate an skb containing a message-specific body beginning with `struct nfp_ccm_hdr`; communication fills version/type/tag, sends it, and expects a reply with the reply bit set and matching tag.

## Dependencies
It depends on kernel bitmap, skbuff, and wait queue support. It forward-declares `struct nfp_app` and `struct nfp_net` so direct and mailbox communication can be used across NFP app modules.

## Integration Points
`ccm.c` implements the direct request/reply functions. `bpf/fw.h` embeds `struct nfp_ccm_hdr` in all BPF firmware messages. `bpf/cmsg.c` uses direct CCM for BPF map operations. Mailbox users use the declared `nfp_ccm_mbox_*` APIs implemented outside this file set.

## Risks
The ABI is compact and shared with firmware; changing enum values, reply-bit position, header size, or endian interpretation breaks all control-message users. Inline skb access assumes callers have already validated length. The mailbox prototypes share the same message type space as direct CCM, so type collisions or reply-size mismatches affect multiple app features.

## Test/Build Signals
Build signals include all CCM users agreeing on header layout and enum names. Runtime signals include successful BPF map CCM exchanges, mailbox TLV negotiation where used, correct rejection of too-short messages before inline helper use, and no pending replies at CCM cleanup.
