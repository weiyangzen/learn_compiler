# Research: sources/linux/net/sctp/sm_make_chunk.c

## Purpose

`sm_make_chunk.c` is the SCTP state-machine support file that constructs outbound SCTP chunks, converts inbound buffers into `struct sctp_chunk` objects, validates INIT/ASCONF/RE-CONFIG parameters, and applies peer-advertised negotiation data to `struct sctp_association`. It is a factory and parser layer rather than the state transition table itself: state functions and side effects ask this file to build protocol chunks such as INIT, INIT ACK, COOKIE ECHO, SACK, HEARTBEAT, ABORT, ERROR, ASCONF, FWD TSN, and RE-CONFIG, while this file handles wire-format layout, padding, byte order, allocation, and selected protocol checks.

The file also owns important association-establishment mechanics. It packs state cookies into INIT ACKs, unpacks COOKIE ECHO state cookies into new associations, verifies INIT-family parameters before processing, initializes peer transports and stream state from INIT/INIT ACK data, and records extension capabilities such as ECN, PR-SCTP, AUTH, ADD-IP/ASCONF, RE-CONFIG, and interleaving.

## Important APIs and Data Structures

Major outward-facing constructors include `sctp_make_init`, `sctp_make_init_ack`, `sctp_make_cookie_echo`, `sctp_make_cookie_ack`, `sctp_make_cwr`, `sctp_make_ecne`, `sctp_make_datafrag_empty`, `sctp_make_sack`, `sctp_make_shutdown`, `sctp_make_shutdown_ack`, `sctp_make_shutdown_complete`, `sctp_make_abort`, `sctp_make_op_error`, `sctp_make_auth`, `sctp_make_heartbeat`, `sctp_make_heartbeat_ack`, `sctp_make_pad`, `sctp_make_asconf_update_ip`, `sctp_make_asconf_set_prim`, `sctp_make_fwdtsn`, `sctp_make_ifwdtsn`, and the stream-reset constructors `sctp_make_strreset_req`, `sctp_make_strreset_tsnreq`, `sctp_make_strreset_addstrm`, `sctp_make_strreset_resp`, and `sctp_make_strreset_tsnresp`.

The central internal allocation path is `_sctp_make_chunk`, wrapped by `sctp_make_control`, `sctp_make_data`, and `sctp_make_idata`. `_sctp_make_chunk` allocates an skb sized to `SCTP_PAD4(sizeof(chunk header) + paylen)`, installs a `struct sctp_chunkhdr`, chunkifies the skb with `sctp_chunkify`, and marks the chunk for AUTH if `sctp_auth_send_cid` requires it. `sctp_make_control` additionally calls `sctp_control_set_owner_w`, which sets skb ownership metadata and retains an active shared key for authenticated control chunks.

Chunk object lifetime is managed with `sctp_chunkify`, `sctp_chunk_free`, `sctp_chunk_hold`, `sctp_chunk_put`, and `sctp_chunk_destroy`. The chunk object tracks skb data, association pointer, protocol subheader pointers in `chunk->subh`, transmit and fragment list nodes, reference count, AUTH chunk/key data, address metadata, transport selection, and flags such as `singleton`, `has_ssn`, `has_tsn`, and `pmtu_probe`.

Wire-format helpers are `sctp_addto_chunk`, `sctp_user_addto_chunk`, `sctp_addto_param`, and `sctp_init_cause`. `sctp_addto_chunk` preserves SCTP 4-byte alignment by inserting padding before the new bytes and updates `chunk_hdr->length` and `chunk_end`. `sctp_addto_param` appends within an existing parameter/error body and updates the same length fields without adding the normal pre-padding. `sctp_init_cause` initializes an SCTP error cause header inside an ERROR or ABORT chunk.

Association-establishment structures manipulated here include `struct sctp_inithdr`, `struct sctp_cookie_param`, `struct sctp_signed_cookie`, `struct sctp_cookie`, `union sctp_params`, address parameters, AUTH parameters, ASCONF `struct sctp_addiphdr` and `struct sctp_addip_param`, FWD TSN skip arrays, and RE-CONFIG parameter structures. Capability and negotiated state is written into `asoc->peer`, `asoc->c`, `asoc->stream`, transport lists, TSN maps, cookie buffers, AUTH peer buffers, and ADD-IP/stream-reset sequence counters.

## Control Flow

Outbound chunk construction follows a repeated pattern: compute payload size including optional parameters, call `sctp_make_control` or `sctp_make_data`, append fixed headers with `sctp_addto_chunk`, append optional parameters, set a response transport when replying to an inbound chunk, then return the chunk or `NULL` on allocation failure. INIT and INIT ACK are the richest examples: they compute local address parameters, supported address types, advertised extensions, ECN/PR-SCTP/adaptation/AUTH parameters, state cookie data for INIT ACK, then serialize all fields in protocol order.

Inbound COOKIE ECHO processing starts in `sctp_unpack_cookie`. It checks that the chunk is large enough for the cookie and embedded INIT, verifies cookie padding, optionally verifies the SHA-256 HMAC over the cookie body, validates verification tag and ports, checks expiration for non-collision cases, and either builds a stale-cookie ERROR or allocates a new association. On success it copies the saved cookie data into the new association, restores bind addresses, initializes TSN/addip/stream-reset counters, copies remembered peer capabilities, and leaves full INIT processing to later side effects.

INIT verification is split from INIT processing. `sctp_verify_init` checks mandatory fixed fields, walks parameters to detect malformed lengths and required state cookie presence for INIT ACK, then calls `sctp_verify_param` for each variable parameter. Verification may create ERROR or ABORT chunks via helpers such as `sctp_process_missing_param`, `sctp_process_inv_mandatory`, `sctp_process_inv_paramlength`, `sctp_process_hn_param`, and `sctp_process_unk_param`. `sctp_process_init` then adds the source peer address, walks INIT parameters through `sctp_process_param`, validates that the packet source matched either the source address or an embedded address, finalizes peer fixed fields, clamps stream counts, initializes TSN tracking and stream state, updates fragmentation limits, allocates an association id, and removes temporary unknown transports.

ASCONF flow is also split between builders, validators, and processors. `sctp_make_asconf_update_ip` and `sctp_make_asconf_set_prim` create outbound ASCONF chunks with correlation IDs. `sctp_verify_asconf` checks layout, address-parameter placement, accepted parameter types, and end pointer alignment. `sctp_process_asconf` creates an ASCONF ACK, processes each request with `sctp_process_asconf_param`, appends response parameters only after failures according to ADD-IP rules, advances the expected peer serial, and caches the ACK for possible retransmission. `sctp_process_asconf_ack` compares an inbound ACK to `asoc->addip_last_asconf`, derives per-parameter status with `sctp_get_asconf_response`, applies successful local bind-address changes through `sctp_asconf_param_success`, disables unsupported ADD-IP parameter types, and frees the cached ASCONF.

FWD TSN and RE-CONFIG builders are simpler serialization paths, but `sctp_verify_reconf` imposes protocol ordering and count constraints. It accepts at most two RE-CONFIG parameters and validates legal combinations such as OUT+IN reset, OUT+response, paired add-stream requests, single TSN reset request, and response chains.

## Dependencies

The file depends on Linux kernel allocation, skb, timer/time, random, crypto, socket, IPv4/IPv6, and scatterlist infrastructure through headers such as `<linux/skbuff.h>`, `<linux/random.h>`, `<crypto/utils.h>`, and `<net/sock.h>`. SCTP-specific declarations come from `<net/sctp/sctp.h>` and `<net/sctp/sm.h>`.

Within SCTP, this file calls association, endpoint, bind-address, transport, TSN map, stream, AUTH, outqueue-facing, AF-specific, and security helpers. Important examples include `sctp_bind_addrs_to_raw`, `sctp_assoc_add_peer`, `sctp_assoc_rm_peer`, `sctp_assoc_lookup_paddr`, `sctp_assoc_set_primary`, `sctp_assoc_del_nonprimary_peers`, `sctp_tsnmap_init`, `sctp_tsnmap_get_ctsn`, `sctp_tsnmap_num_gabs`, `sctp_stream_init`, `sctp_assoc_update_frag_point`, `sctp_auth_asoc_set_default_hmac`, `sctp_auth_send_cid`, `sctp_auth_shkey_hold/release`, `sctp_ulpevent_make_authkey`, and `security_sctp_bind_connect`.

Protocol layout depends heavily on SCTP constants, parameter/chunk ids, error cause ids, padding macros, byte-order helpers, and union overlays defined outside this file. The file assumes `sctp_walk_params` stops at invalid parameter boundaries and exposes `param.v` for end-pointer validation.

## Integration Points

The state functions and side-effect interpreter consume these APIs whenever they need a concrete protocol response or need to process INIT-family data. For example, side effects call `sctp_make_init_ack`, `sctp_make_cookie_echo`, `sctp_make_shutdown`, `sctp_make_sack`, and `sctp_process_init`; state functions are expected to call verification helpers before parameter processing.

The output path receives chunks built here through outqueue commands. Transport choice is carried in `chunk->transport`, often copied from the inbound chunk to follow SCTP reply-address rules. AUTH integration is automatic for chunks whose type requires authentication: control chunks hold shared keys and their skb destructor releases them, potentially generating an AUTH key free notification.

Association setup integrates with endpoint registration and later side effects. `sctp_make_temp_asoc` creates temporary CLOSED associations for inbound packets, `sctp_unpack_cookie` reconstructs association state from cookies, and `sctp_process_init` finalizes peer transport lists and stream/TSN state. ADD-IP processing integrates with local bind address state, peer transport lists, heartbeat timers, and path retransmission.

The ULP/user-facing integration is indirect. This file creates error chunks and negotiated state that later side effects deliver as notifications or socket behavior, but it does not itself own the top-level state-machine dispatch.

## Risks

The highest-risk areas are length accounting, padding, and pointer walking. Many functions pre-compute a chunk size, allocate exactly once, then append several fixed and variable fields. A mismatch between computed `chunksize`, `SCTP_PAD4` use, parameter lengths, and `sctp_addto_chunk` or `sctp_addto_param` behavior can produce overflows, malformed chunks, or kernel BUGs because several append helpers assume sufficient tailroom.

Inbound parameter parsing is security-sensitive. The file handles peer-controlled lengths, unknown parameters, cookies, embedded INIT chunks, ASCONF address parameters, and RE-CONFIG combinations. Incorrect validation can lead to accepting malformed protocol state, reading past `chunk_end`, deleting or adding incorrect peer addresses, or creating misleading error responses. The HOST_NAME, ADD-IP-without-AUTH, AUTH random length, CHUNKS length, HMAC list, ASCONF placement, and RE-CONFIG ordering checks are notable guardrails.

Cookie handling is sensitive because it reconstructs association state from network data. MAC verification, expiration time selection, vtag/port comparisons, raw address restoration, and allocation cleanup need to remain consistent. Changes here can break association setup, create stale-cookie loops, or weaken cookie authentication.

Reference ownership is subtle. Control chunks can retain AUTH shared keys through skb destructors; ASCONF ACKs are both returned and retained on `asoc->asconf_ack_list`; `sctp_process_asconf_ack` frees `addip_last_asconf`; and chunk references interact with skb ownership. Missing holds or puts can leak chunks/transports or use freed data.

ASCONF operations mutate association transport and bind-address state based on peer requests. Risks include deleting the last peer address, deleting the source address, accepting wildcard semantics incorrectly, failing to update route caches after local address changes, or bypassing `security_sctp_bind_connect` decisions.

## Test/Build Signals

Useful build signals are normal kernel compilation of `net/sctp/sm_make_chunk.o`, sparse/endian warnings for `__be16` and `__be32` conversions, and compiler warnings around pointer arithmetic on `void *`, signed/unsigned length arithmetic, and unreachable fallthroughs. Because this file uses protocol overlays heavily, byte-order and bounds warnings are especially meaningful.

Runtime signals should cover SCTP association setup and teardown, INIT/INIT ACK negotiation with IPv4 and IPv6 address parameters, AUTH-enabled and AUTH-disabled handshakes, stale COOKIE ECHO behavior, malformed INIT parameter lengths, unknown parameter actions, SACK generation with gaps and duplicates, HEARTBEAT/HEARTBEAT ACK serialization, ABORT/ERROR cause construction, ADD-IP ASCONF add/delete/set-primary success and failure paths, FWD TSN generation, and RE-CONFIG verification/building. KASAN, KMSAN, UBSAN, lockdep, and SCTP selftests or packet-level interop tests are valuable because many defects surface as skb bounds, lifetime, or protocol-layout errors.
