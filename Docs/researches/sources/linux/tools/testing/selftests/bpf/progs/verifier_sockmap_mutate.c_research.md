# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_sockmap_mutate.c

## Purpose
This file tests where sockmap and sockhash mutation helpers are permitted. It verifies deletion, update, lookup-and-update, and lookup-and-delete behavior across tc, flow dissector, iterator, raw tracepoint, sk_lookup, sk_reuseport, socket filter, sockops, and XDP program types.

## Important APIs/Data Structures
The file declares minimal `struct sock` and `struct bpf_iter__sockmap` shapes, a sockmap and a sockhash map, and a global `zero` key. Inline helpers call `bpf_map_delete_elem`, `bpf_map_update_elem`, `bpf_map_lookup_elem`, and `bpf_sk_release` where needed. Program sections use both context-derived sockets and looked-up socket references.

## Control Flow
Shared inline routines delete from maps, update maps with a socket pointer, look up a socket and update/delete another map, and release looked-up sockets. Each exported program calls a relevant routine for its program type. Allowed contexts return success after the mutation. Disallowed contexts intentionally call mutation helpers from restricted program types and expect verifier rejection.

## Dependencies
The file depends on `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, and `bpf_misc.h`. It depends on verifier knowledge of program-type helper allowlists and lock/context restrictions for sockmap updates.

## Integration Points
It integrates with sockmap/sockhash verifier rules, helper availability tables, and socket-reference lifetime tracking. It also verifies that dedicated sockops update paths are treated differently from generic sockops contexts.

## Risks
Helper allowlists and context restrictions for sockmap mutation are security-sensitive and may evolve. The flow dissector update case rejects because `bpf_sk_release` is unavailable, while raw tracepoint and generic sockops update cases reject because sockmap updates are forbidden in those contexts; these messages should remain aligned with verifier policy.

## Test/Build Signals
Expected successes include scheduler action/classifier, iterator, sk_lookup, sk_reuseport, socket filter, delete-only sockops, dedicated sockops update, and XDP delete paths. Expected failures include messages such as `program of this type cannot use helper bpf_sk_release` and `cannot update sockmap in this context`.
