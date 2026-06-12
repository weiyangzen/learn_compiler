# Research: sources/linux/include/linux/sunrpc/xdrgen/nlm4.h

## Purpose
Provides generated XDR definitions, enums, structs, procedure numbers, and encoded-size macros for the NLMv4 network lock manager protocol.

## Important APIs/data structures
Definitions include netobj/string limits, share mode/access enums, integer aliases, `nlm4_stats`, holder/test/stat/result/lock argument structs, share and notify structs, NLM procedure number enum, `NLM4_PROG`, and `NLM4_*_sz` plus max argument size macros.

## Control flow
The header is declarative. Lock manager encode/decode paths use the generated structures and size macros to marshal TEST, LOCK, CANCEL, UNLOCK, GRANTED, SHARE, UNSHARE, NM_LOCK, FREE_ALL, and notification procedures.

## Dependencies
Depends on generated `_defs.h` types and XDR size constants.

## Integration points
Used by lockd/NLMv4 generated or hand-written XDR routines and RPC procedure tables.

## Risks
Procedure numbers, status values, and size macros are wire ABI. Large netobj/string maxima must be checked by decoders to avoid overrun or memory pressure.

## Test/build signals
lockd/NLMv4 build coverage, network lock interoperability, malformed string/netobj length tests, and procedure table size checks are useful signals.
