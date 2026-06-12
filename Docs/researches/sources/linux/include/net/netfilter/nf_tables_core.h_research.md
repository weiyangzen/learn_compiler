# Research: sources/linux/include/net/netfilter/nf_tables_core.h

## Purpose
Declares builtin nftables core expression and set backend types plus compact fast-path private data layouts and evaluator entry points used by the nftables interpreter.

## Important APIs/Data Structures
Exports core expression types such as immediate, cmp, counter, lookup, bitwise, byteorder, payload, dynset, range, meta, rt, exthdr, last, objref, and inner. Defines fast private structs for bitwise, cmp, cmp16, immediate, conntrack, and payload expressions. Exposes static keys for counters and tracing, set backend types, set lookup helpers for hash/rbtree/bitmap/pipapo variants, evaluator functions, inner tunnel context, payload inner helpers, object reference evaluators, and dynset element creation.

## Control Flow
During rule evaluation, core expression ops dispatch to the declared evaluator functions; fast variants use compact private structs to avoid generic overhead. Set lookups return extension blocks for matched elements. Inner payload/meta handling uses tunnel context to evaluate encapsulated headers.

## Dependencies
Depends on nftables core structs, static keys, set extension layout, register model, packet info, and per-expression private data conventions.

## Integration Points
Used by nf_tables core module initialization, builtin expression modules, set backend implementations, and packet-path interpreter code.

## Risks
Fast expression layouts must match parser initialization exactly. Static keys for counters/tracing change packet-path cost. Set backend lookup helpers expose backend-specific assumptions while returning common extensions; stale or expired elements must be handled consistently.

## Test/Build Signals
Build signals include `nf_tables_core_module_init()` resolving all builtin symbols. Runtime signals include correct evaluation of immediate/cmp/payload/meta/lookup/dynset/range/byteorder expressions and static-key changes when counters or tracing are enabled.
