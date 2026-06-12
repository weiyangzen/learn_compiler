# Research: sources/linux/net/smc/smc_clc.c

## Purpose

`smc_clc.c` implements Connection Layer Control negotiation over the internal TCP socket. It manages UEID/SEID netlink state, validates and parses CLC messages, computes IP prefix compatibility, sends and receives proposal/accept/confirm/decline messages, negotiates SMC version/release/features, and initializes hostname/EID table state.

## Important APIs/data structures

- Netlink-facing UEID/SEID APIs: `smc_nl_add_ueid()`, `smc_nl_remove_ueid()`, `smc_nl_flush_ueid()`, `smc_nl_dump_ueid()`, `smc_nl_dump_seid()`, `smc_nl_enable_seid()`, and `smc_nl_disable_seid()`.
- `smc_clc_match_eid()` negotiates a common system or user EID.
- `smc_clc_wait_msg()` receives a complete CLC message from the TCP byte stream, validates headers/trailers, handles declines, and drains oversized messages.
- Send APIs include `smc_clc_send_decline()`, `smc_clc_send_proposal()`, `smc_clc_send_confirm()`, and `smc_clc_send_accept()`.
- Feature validation APIs include `smc_clc_srv_v2x_features_validate()`, `smc_clc_clnt_v2x_features_validate()`, and `smc_clc_v2x_features_confirm_check()`.
- Static validation helpers check proposal, accept/confirm, decline, eyecatcher, length, and trailer correctness.
- Prefix helpers set and match IPv4/IPv6 prefix data for SMC-R subnet compatibility.

## Control flow

UEID/SEID management uses `smc_clc_eid_table`, protected by a read/write lock. Netlink add validates EID content, prevents duplicates, enforces `SMC_CLC_MAX_UEID`, and appends entries. Remove and flush delete entries. SEID enable/disable is only supported on s390 paths, with disable requiring UEID entries.

Receive flow in `smc_clc_wait_msg()` first peeks the fixed CLC header with a temporary receive timeout, determines the full message length, verifies expected type or decline, then receives exactly the available buffer length and validates message structure. If the message is larger than the caller's buffer, it disables trailer checking for the truncated in-buffer validation and drains the remaining TCP bytes. A received decline records peer diagnosis and can mark the link group synchronized-error state if first contact failed.

Proposal sending in `smc_clc_send_proposal()` builds a multi-part message: base proposal, SMC-D info area, optional IP prefix area, optional v2 client options, user EIDs, optional SMC-Dv2 extension and GID/CHID entries, and trailer. It fills SMC-R local GID/MAC/system ID, SMC-D ISM GID/CHID, v2 release/features, UEIDs, SEID, offered ISM devices, RoCEv2 GID, and link-group limits. It sends the parts with `kernel_sendmsg()`.

Accept/confirm sending uses `smc_clc_send_confirm_accept()`. It selects SMC-D or SMC-R preparation, fills wire fields, first-contact extension data, optional feature/link limits, optional GID-list extension for SMC-R confirm, and trailer, then sends the constructed vectors over the CLC socket. `smc_clc_send_confirm()` and `smc_clc_send_accept()` wrap this shared builder and translate short send/error cases into handshake reasons.

Feature validation clamps or validates release-one v2 extension values. Server-side validation reads proposal limits and net namespace sysctls to derive maximum connections/links. Client-side validation reads first-contact extension data. Confirm checking verifies that the client echoes release and negotiated values when first-contact v2 data is present.

## Dependencies

This file depends on the wire structures and constants in `smc_clc.h`, socket/connection state in `smc.h`, ISM helpers for system EID/GID/CHID and emulated-ISM handling, IB helpers for system ID, netdevice/IP prefix APIs, net namespace sysctls, and generic netlink attributes from `smc_netlink`.

## Integration points

- `af_smc.c` calls proposal/accept/confirm/decline senders and wait/feature validation functions from client and server handshake flows.
- `smc_clc_match_eid()` feeds SMC-Dv2 and v2 negotiation decisions in the listen/connect paths.
- Prefix matching protects SMC-R setup by ensuring TCP endpoints and RoCE resources are in compatible IP prefix context.
- Netlink UEID/SEID operations expose administrator-configured EID policy used in v2 proposal matching.
- CLC decline reasons defined in `smc_clc.h` drive fallback and statistics in `af_smc.c`.

## Risks

- CLC messages are variable-length and composed of packed substructures with offsets; length or offset mistakes can produce protocol desynchronization on the underlying TCP stream.
- `smc_clc_wait_msg()` intentionally drains excess bytes after truncated receive. If validation accepts a malformed oversized message, later handshake parsing could operate on incomplete data.
- UEID table state is protected by an rwlock, but proposal construction reads `seid_enabled` outside an obvious read-lock in one path after earlier table access; concurrent netlink changes could affect consistency.
- The send path for confirm/accept builds multiple `kvec` entries but calls `kernel_sendmsg(smc->clcsock, &msg, vec, 1, ntohs(clc->hdr.length))`. Since `i` is incremented for extensions/trailer but `1` is passed as vector count, only the first vector is supplied while the requested length includes later vectors. In this subset, that is a high-risk short-send or out-of-bounds send bug unless hidden kernel semantics compensate elsewhere.
- Endian bitfields and packed layout must match the external SMC specification exactly.
- Feature negotiation must remain symmetric between proposal, accept, confirm, and fallback; otherwise peers can disagree about release, max links, max connections, or supplemental features.

## Test/build signals

- Build should include s390 and non-s390 configurations, IPv4 and IPv6, SMC-Dv1/v2 and SMC-Rv1/v2 paths, and emulated-ISM support.
- Protocol tests should feed malformed CLC messages: bad eyecatcher, bad type, short header, excessive length, invalid offsets, too many UEIDs/GIDs, and missing trailers.
- Handshake tests should cover proposal-only fallback, decline receipt, v1/v2 accept/confirm, first-contact extensions, SEID/UEID matching, max connection/link negotiation, and release mismatch.
- Netlink tests should add duplicate/invalid UEIDs, flush tables, toggle SEID support, and dump state.
- Prefix tests should cover IPv4 subnet match/mismatch, IPv6 prefix arrays, VLAN lookup errors, and route/prefix failure decline codes.
