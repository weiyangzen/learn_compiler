# Research: sources/linux/net/sched/em_meta.c

## Purpose
`em_meta.c` implements `TCF_EM_META`, an extended match that compares metadata values collected from the packet, device, route, socket, kernel load state, or user-provided constants. It supports integer and variable-length string-like meta types.

## Important APIs and Data Structures
- `em_meta_ops` registers the ematch kind.
- `struct meta_value` stores a `tcf_meta_val` descriptor plus optional constant value and length.
- `struct meta_match` stores left and right values.
- `struct meta_ops __meta_ops[type][id]` maps supported meta ids to collector functions.
- `struct meta_type_ops` provides type-specific `change`, `compare`, `apply_extras`, `dump`, and optional `destroy` callbacks.

## Control Flow
`em_meta_change()` parses a required `TCA_EM_META_HDR`, validates that both sides use the same meta type and supported IDs, allocates `meta_match`, copies descriptors, and imports optional constant data through type-specific `change()` callbacks. `em_meta_match()` calls `meta_get()` for both sides. Constants are returned directly; dynamic values call the collector table and then type-specific extras such as integer mask/shift or variable-length shift. The comparison result is evaluated with `EQ`, `LT`, or `GT`.

Collectors cover random value, load averages, device index/name, VLAN tag, skb priority/protocol/type/length/hash/mark/tcindex, route classid/iif, and many socket fields. Dump reconstructs the metadata header and any constant values. Destroy releases variable-length constants.

## Dependencies
The file depends on skb, netdevice, route/dst, socket, VLAN, random, load average, and TC ematch UAPI definitions. Some route classid behavior depends on `CONFIG_IP_ROUTE_CLASSID`.

## Integration Points
It plugs into generic ematch boolean trees. User space supplies two meta descriptors and optional left/right constant payloads. The module exposes kernel and packet metadata to any classifier that supports ematches without requiring a dedicated classifier.

## Risks
Collectors can fail when required context is missing, such as no skb device, no dst, or no full socket; failures produce non-match. Integer constant size accepts `unsigned long` or `u32`, so ABI width matters. Variable matching compares length first and then bytes, with shift only shrinking the observed object length. Unsupported meta ids return `-EOPNOTSUPP` at configuration time.

## Test/Build Signals
Build signal is registration of `TCF_EM_META`. Runtime tests should cover constant-vs-dynamic integer comparisons, variable device-name comparisons, missing socket/dst contexts, mask and shift modifiers, unsupported IDs, dump of constants, and boolean expression behavior through the ematch core.
