# Research: sources/linux/security/apparmor/include/match.h

## Purpose
This header defines the packed DFA format and matching API used by AppArmor policy databases. It is the contract between serialized parser output, policy unpacking, and runtime permission matching.

## Important APIs/data structures
`struct table_set_header` and `struct table_header` describe serialized DFA table sets. Table IDs cover accept, base, check, default, equivalence class, metadata, accept2, and next tables. `struct aa_dfa` holds a kref, flags, out-of-band limit, and table pointers. `aa_state_t` is the state type. `struct match_workbuf` tracks recent states for left-match loop detection.

## Control flow
`aa_dfa_unpack()` validates and converts a serialized table blob into host-native tables. Runtime matching uses `aa_dfa_match_len()`, `aa_dfa_match()`, `aa_dfa_next()`, out-of-band transitions, accept-until variants, and `aa_dfa_leftmatch()`. Refcount helpers `aa_get_dfa()` and `aa_put_dfa()` manage DFA lifetime.

## Dependencies
It depends on Linux kref and fixed-width kernel types. The packed format uses network byte order and conversion helpers in the implementation. Accept flags and match flags must agree with the policy compiler/parser.

## Integration points
`match.c` implements the declared routines. `policy.h` stores an `aa_dfa` inside `aa_policydb`, and mediation code uses DFA states to look up `aa_perms`. `lib.h` exposes `aa_dfa_null_transition()` for pair-separated matching.

## Risks
The table format is security-sensitive: invalid bounds, duplicate tables, unsupported flags, or bad diff-encoding chains can lead to wrong policy decisions or memory errors. Accept-table width flags must match caller expectations. Out-of-band transition support is deliberately limited.

## Test/build signals
Build signals include policy unpack users compiling with DFA APIs. Runtime signals include successful unpacking of built-in `nulldfa` and `stacksplitdfa`, rejection of malformed tables, and correct matching with and without equivalence-class tables.
