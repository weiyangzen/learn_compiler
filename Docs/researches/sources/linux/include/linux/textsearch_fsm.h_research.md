# Research: sources/linux/include/linux/textsearch_fsm.h

## Purpose
Defines token types and recurrence modes for finite-state-machine based text searching.

## Important APIs/Data Structures
Token type constants represent specific characters and character classes such as wildcard, digit, xdigit, print, alpha, alnum, ASCII, control, graph, lower, upper, punct, and space. Recurrence constants represent single, optional, any, one-or-more, and head-ignore modes. `struct ts_fsm_token` stores a type, recurrence, and value byte.

## Control Flow
Parser or matcher code builds arrays of `ts_fsm_token` entries and interprets type plus recurrence to walk input bytes. This header contains declarations only.

## Dependencies
The header includes kernel integer types.

## Integration Points
The FSM token format complements the generic `textsearch.h` framework for algorithms that need class-aware or wildcard matching.

## Risks
The max constants are derived from sentinel enum entries and should remain in sync with parser validation. Token values are narrow, so callers must handle byte-oriented matching explicitly.

## Test/Build Signals
Build consumers of FSM text search. Matcher tests should validate every character class, optional and repeating recurrence, wildcard behavior, and invalid token rejection.
