# Research: sources/linux/security/apparmor/match.c

## Purpose
This file implements AppArmor's DFA unpacking, validation, lifetime management, and runtime string/state matching engine. Policy databases use this engine to convert path, label, network, and class-specific inputs into accept states and permission indexes.

## Important APIs/data structures
`unpack_table()` parses one serialized DFA table, validates type/length, converts big-endian data, and allocates aligned table storage. `verify_table_headers()` checks required table presence and compatible sizes. `verify_dfa()` bounds-checks states/transitions and validates diff-encoded default chains. `aa_dfa_unpack()` builds a full `aa_dfa`. Runtime APIs include `aa_dfa_match_len()`, `aa_dfa_match()`, `aa_dfa_next()`, `aa_dfa_outofband_transition()`, `aa_dfa_match_until()`, `aa_dfa_matchn_until()`, and `aa_dfa_leftmatch()`.

## Control flow
Unpack flow reads the table-set header, checks magic/header size/flags, iterates table blobs, rejects duplicate or unsupported tables, remaps 16-bit default/next/check tables to 32-bit tables, validates table headers, optionally validates state graph bounds, and returns either a ready DFA or an `ERR_PTR`. Matching flow uses base/default/next/check tables and optional equivalence-class mapping to advance states. Left-match flow records recent states in a ring buffer and detects loops before finishing the remaining match through the normal matcher.

## Dependencies
It includes Linux errno, kernel, mm, slab, vmalloc, err, kref, and unaligned access helpers plus AppArmor `lib.h` and `match.h`. It relies on packed table constants and flags from the header.

## Integration points
`lsm.c` unpacks built-in `nulldfa` and `stacksplitdfa` during initialization. `policy.h` stores DFAs in `aa_policydb`. `ipc.c`, `lib.c`, and other mediation paths call DFA transition/match helpers through policy rules.

## Risks
The matcher is a security-critical parser and interpreter. Missing bounds checks can corrupt memory; accepting malformed flags can alter policy decisions. Diff-encoded states require loop detection during verification. `aa_dfa_outofband_transition()` uses an out-of-band character path and depends on limited `max_oob` support. `match_char` follows defaults and must terminate under verified table invariants.

## Test/build signals
Runtime signals include successful boot-time unpack of built-in DFAs, rejection of malformed DFA blobs, correct state transitions with and without equivalence classes, correct accept-until return positions, and stable left-match counts for patterns with loops. Build signals include all policydb users compiling against the DFA API.
