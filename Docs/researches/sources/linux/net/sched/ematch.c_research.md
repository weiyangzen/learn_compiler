# Research: sources/linux/net/sched/ematch.c

## Purpose
`ematch.c` implements the generic TC extended match API. It registers ematch modules, validates user-provided ematch trees, destroys and dumps those trees, and evaluates boolean expressions over individual ematch predicates.

## Important APIs and Data Structures
- `tcf_em_register()` and `tcf_em_unregister()` manage the global `ematch_ops` list under `ematch_mod_lock`.
- `struct tcf_ematch_ops` is supplied by individual ematch modules and contains kind, fixed data length, match/change/destroy/dump callbacks, owner module, and list link.
- `struct tcf_ematch_tree` stores a header and array of compiled `struct tcf_ematch` entries.
- `TCF_EM_CONTAINER` is a special virtual ematch that jumps to another expression sequence.
- `CONFIG_NET_EMATCH_STACK` bounds nested container evaluation depth.

## Control Flow
`tcf_em_tree_validate()` parses the top-level tree netlink attributes, allocates the match array sized by `nmatches`, and walks nested match attributes in strict increasing order. `tcf_em_validate()` validates relation flags, handles container references, loads ematch modules by kind, optionally autoloads missing modules and returns `-EAGAIN`, checks fixed data lengths, and either delegates configuration to module `change()` or copies/simple-stores data.

`tcf_em_tree_destroy()` walks all matches, calls module destroy callbacks or generic data free, drops module references, and frees the match array. `tcf_em_tree_dump()` reconstructs the tree header and list, writing each ematch header followed by module-specific dump data, container/simple u32 data, or generic copied payload.

`__tcf_em_tree_match()` evaluates the compiled expression. It walks matches linearly, pushes the current index when encountering a container jump, evaluates module match callbacks with optional inversion, applies early-end relation logic, and pops back to caller sequences until the stack is empty.

## Dependencies
The file depends on netlink parsing, RTNL/module autoloading, module reference counting, skb classification context, and TC ematch flag/relation helpers from packet classifier headers.

## Integration Points
Classifier modules use this API to accept ematch trees as optional match extensions. Individual ematch modules register their operations here. User space encodes boolean expressions as ordered arrays plus container jumps; this file turns that representation into executable kernel state.

## Risks
Tree validation must reject malformed relation flags, out-of-order attributes, invalid container references, backward jumps, and mismatched match counts to avoid loops or undefined references. Module autoload intentionally drops RTNL and returns `-EAGAIN`, so callers must replay safely. Runtime nested containers are bounded by `CONFIG_NET_EMATCH_STACK`; overflow returns `-1` after a rate-limited warning. Dump paths must maintain netlink lengths manually for each match attribute.

## Test/Build Signals
Build signal is exported symbols for ematch registration/tree operations. Runtime tests should cover registering duplicate kinds, missing modules and `-EAGAIN`, fixed and custom-change ematches, simple-data ematches, invalid container references, nested boolean expressions, stack overflow protection, destroy cleanup, and dump/restore round trips.
