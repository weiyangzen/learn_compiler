# Research: sources/linux/drivers/net/ethernet/marvell/prestera/prestera_span.c

## Purpose
`prestera_span.c` implements SPAN/mirroring session management for Prestera flow rules. It maps a destination `prestera_port` to a hardware span ID, refcounts shared use of that ID, binds ACL/flow rules to mirror toward the span, and releases hardware sessions when no rules use them.

## Important APIs and Data Structures
- Public lifecycle: `prestera_span_init()` allocates `sw->span`; `prestera_span_fini()` warns if entries remain and frees it.
- Public rule APIs: `prestera_span_rule_add()` binds a flow block binding to a mirror destination and `prestera_span_rule_del()` unbinds it.
- `struct prestera_span_entry` records a destination port, hardware span ID, list node, and refcount.
- `struct prestera_span` stores the owning switch pointer and list of active entries.
- Private helpers find span entries by hardware ID or destination port, create/delete entries, and get/put hardware span IDs.

## Control Flow
Initialization creates an empty span entry list. When a mirror rule is added, the code rejects bindings that already have a span ID, finds or allocates a span entry for the destination port, obtains a hardware span ID with `prestera_hw_span_get()` if needed, binds the source binding's port to that span ID with `prestera_hw_span_bind()`, and stores the ID in the binding.

When a rule is deleted, the code verifies that a span ID is present, unbinds the source port with `prestera_hw_span_unbind()`, decrements the span entry refcount, releases the hardware span ID with `prestera_hw_span_release()` if it reaches zero, deletes the entry, and resets the binding span ID to `PRESTERA_SPAN_INVALID_ID`.

## Dependencies
- Prestera core structures from `prestera.h`.
- Hardware mirror calls from `prestera_hw.h`.
- Flow/ACL binding structures from `prestera_acl.h` and `prestera_flow.h`.
- Kernel list and refcount APIs.

## Integration Points
- Flow classifier/ACL offload code calls `prestera_span_rule_add()` and `prestera_span_rule_del()` when offloading mirror actions.
- Hardware span IDs are shared for multiple rules targeting the same destination port.
- `binding->span_id` is the state handoff between flow binding lifecycle and span session lifetime.

## Risks
- `PRESTERA_SPAN_INVALID_ID` is `-1`, while span IDs passed to helpers are `u8`; callers must keep the signed sentinel in `binding->span_id` rather than converting it accidentally.
- If `prestera_hw_span_release()` fails during put, the entry remains in the list with a refcount that has already reached zero, which can make later lifetime behavior fragile.
- The code assumes rule add/delete calls are serialized by the caller; there is no local lock around the span entry list or refcounts.
- Finalization only warns on leaked entries; it does not forcibly release remaining hardware span IDs.

## Test and Build Signals
- Build must resolve Prestera hardware span and flow binding symbols.
- Runtime tests should add multiple mirror rules to the same destination and verify a shared span ID is refcounted and released after the last delete.
- Error-path tests should cover duplicate add, delete without active span, hardware bind failure unwind, and finalization without leaked entries.
