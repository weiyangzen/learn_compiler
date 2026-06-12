# Research: sources/linux/lib/ts_fsm.c

## Purpose
This file implements the `fsm` textsearch algorithm, a token-driven finite state machine for matching specific characters, wildcard/type classes, and recurrence forms.

## Important APIs/Data Structures
`struct ts_fsm` stores a token count and flexible array of `struct ts_fsm_token`. `token_map[]` translates public token types into ctype-style bit masks, and `token_lookup_tbl[256]` maps bytes to accepted classes. The module exports behavior through `struct ts_ops fsm_ops`.

## Control Flow
`fsm_init()` validates token-array length, rejects empty patterns and `TS_IGNORECASE`, checks token type/recurrence bounds, enforces `TS_FSM_HEAD_IGNORE` only as the first non-final token, allocates a config, copies tokens, and maps token types to masks. `fsm_find()` pulls data blocks, decides strict versus non-strict mode, walks tokens, handles recurrence types (`SINGLE`, `PERHAPS`, `MULTI`, `ANY`, and `HEAD_IGNORE`), updates `state->offset` on a match, and returns `UINT_MAX` on failure. Module init/exit register and unregister `fsm_ops`.

## Dependencies
The file depends on `linux/textsearch.h`, `linux/textsearch_fsm.h`, ctype definitions, module infrastructure, and caller block callbacks.

## Integration Points
Consumers select it through `textsearch_prepare("fsm", token_array, len, ...)`. It shares the generic textsearch lifecycle while interpreting the pattern as an array of FSM tokens rather than bytes.

## Risks
Token validation is critical because runtime matching assumes valid recurrence and type values. Non-strict matching and `HEAD_IGNORE` have different mismatch behavior from strict matching. The implementation does not support `TS_IGNORECASE`.

## Test/Build Signals
Build success confirms token definitions match the FSM implementation. Runtime signals include `-EINVAL` for invalid token streams or ignorecase requests, and correct `state->offset` advancement after matches.
