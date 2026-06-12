# Research: sources/linux/net/smc/smc_clc.h

## Purpose

`smc_clc.h` defines the CLC wire protocol contract used during SMC connection setup. It contains message type constants, SMC mode constants, decline reason codes, packed message layouts for proposal/accept/confirm/decline, v2 extension structures, helper accessors for variable-length areas, and prototypes for the CLC implementation.

## Important APIs/data structures

- Message types: `SMC_CLC_PROPOSAL`, `SMC_CLC_ACCEPT`, `SMC_CLC_CONFIRM`, and `SMC_CLC_DECLINE`.
- SMC mode constants: `SMC_TYPE_R`, `SMC_TYPE_D`, `SMC_TYPE_N`, and `SMC_TYPE_B`.
- Decline reason codes classify memory, timeout, configuration, no-device, unsupported mode, prefix mismatch, version/release negotiation, link, route, sync, peer-decline, and internal errors.
- `struct smc_clc_msg_hdr` is the common packed CLC header with eyecatcher, type, length, version, and v1/v2 type bits.
- Proposal structures include local SMC-R identity (`struct smc_clc_msg_local`), IPv4/IPv6 prefix data, SMC-D GID/CHID data, v2 client options, user EIDs, SMC-Dv2 extension, and the aggregate `struct smc_clc_msg_proposal_area`.
- Accept/confirm structures include SMC-R fields (`struct smcr_clc_msg_accept_confirm`), SMC-D fields (`struct smcd_clc_msg_accept_confirm_common` plus v2 data), first-contact extension structures, optional GID-list extension, and `struct smc_clc_msg_accept_confirm`.
- Decline structures include v1 and v2 layouts with peer diagnosis fields.
- Inline helpers locate proposal prefix data, SMC-D info, v2 extension, SMC-Dv2 extension, first-contact extension, and convert boolean SMC-R/SMC-D availability to type codes.

## Control flow

The header supports a three-message successful handshake. A client sends a proposal with offered SMC-R/SMC-D modes, local addressing/device information, optional prefixes, and v2 extension data. A server replies with accept selecting SMC-R or SMC-D and returning resource identifiers such as QPN/rkey/RMB address for SMC-R or GID/token/linkid for SMC-D. The client replies with confirm. Either side can send decline with a diagnosis code.

Variable-length message parsing is offset-based. `smc_clc_proposal_get_prefix()` uses `iparea_offset`; `smc_get_clc_v2_ext()` starts from the SMC-D proposal area and its `v2_ext_offset`; `smc_get_clc_smcd_v2_ext()` uses `smcd_v2_ext_offset`; and `smc_get_clc_first_contact_ext()` derives the extension start from the fixed v2 accept/confirm layout and whether the selected transport is SMC-D or SMC-R.

## Dependencies

The header includes RDMA verbs, UAPI SMC definitions, `smc.h`, and `smc_netlink.h`. It depends on constants such as `SMC_SYSTEMID_LEN`, `SMC_MAX_EID_LEN`, `SMC_MAX_HOSTNAME_LEN`, and local endian bitfield configuration. Consumers are mainly `smc_clc.c` and `af_smc.c`.

## Integration points

- `af_smc.c` uses decline codes, mode helpers, and parsed accept/confirm fields to drive connect/listen decisions and fallback.
- `smc_clc.c` uses the packed structures to construct and validate all CLC messages.
- SMC-R setup consumes QPN, PSN, rkey, RMB DMA address, GID/MAC, MTU, EID, and GID-list fields.
- SMC-D setup consumes GID, GID extension, CHID, DMB token, DMBE index/size, link ID, EID, and system EID fields.
- Netlink UEID/SEID policy interacts with v2 EID structures and matching prototypes declared here.

## Risks

- Many structures are packed or explicitly aligned because they are wire format. Reordering, padding, or adding fields outside the guarded `struct_group_tagged()` areas can break protocol layout.
- Offset helpers return raw pointers inside variable-length buffers and only perform limited max-offset checks. Callers must validate total lengths before dereferencing returned extension pointers.
- Endian-specific bitfields must match the protocol specification on both big-endian and little-endian builds.
- Decline code semantics are part of fallback behavior; reusing a code for a different failure mode can alter whether AF_SMC falls back or reports an error.
- `smc_get_clc_first_contact_ext()` returns `NULL` for v1 or non-first-contact messages; callers must not dereference it without checking the header/typev2 conditions they expect.

## Test/build signals

- Compile-time layout assertions around v2 extension fixed-size groups should remain passing.
- Build coverage should include endian variants and configurations with/without s390-specific SEID behavior.
- Parser tests should validate extension offset boundaries, first-contact extension location for both SMC-R and SMC-D, and proposal prefix offsets.
- Interoperability tests should confirm generated proposal, accept, confirm, and decline lengths match actual serialized vector lengths.
