# Research: sources/linux/tools/testing/selftests/bpf/verifier/ctx_skb.c

## Purpose
This file is a broad verifier test suite for `struct __sk_buff` context access. It covers field read/write permissions, program-type-specific skb metadata policy, direct packet access, control-buffer (`cb`) bounds/alignment, socket versus tc behavior, GSO/hwtstamp/wire length fields, and packet pointer comparison checks.

## Important APIs/Data Structures
The cases use `offsetof(struct __sk_buff, ...)`, `BPF_LDX_MEM`, `BPF_STX_MEM`, helper calls such as `map_lookup_elem`, `BPF_DIRECT_PKT_R*`-style packet setup macros, map fixups, program types including `SK_SKB`, `SOCKET_FILTER`, `SCHED_CLS`, `SCHED_ACT`, `CGROUP_SKB`, and `CGROUP_SOCK`, plus flags such as `F_LOAD_WITH_STRICT_ALIGNMENT` and `F_NEEDS_EFFICIENT_UNALIGNED_ACCESS`.

## Control Flow
The early tests validate normal skb field reads and reject invalid context comparisons or helper/map pointer comparisons. The middle sections isolate socket fields and SK_SKB permissions, including which fields can be read or written and whether direct packet reads/writes are allowed. A large group tests `cb` byte/half/word/double accesses, including alignment and out-of-bounds cases. Later tests cover writable fields from socket and tc programs, invalid direct context access to packet data fields, GSO segment/size permissions, timestamp permissions, wire length permissions, and accepted packet-bound comparisons.

## Dependencies
The file depends on the verifier's skb context access tables, program-type-specific policies, map fixups, packet direct-access models, and strict-alignment handling.

## Integration Points
This is a major integration point for networking BPF verifier behavior. It ties context field metadata, packet pointer arithmetic, helper side effects, unprivileged pointer-leak policy, and program attach type policy together.

## Risks
Because `__sk_buff` evolves, offset and permission changes can invalidate expectations. Many rejections match the generic `invalid bpf_context access`, so a changed rejection point may still look superficially similar. Alignment-dependent tests must be interpreted with their flags.

## Test/Build Signals
Passing signals include accepted valid field and direct packet accesses, rejections for invalid context access, `different pointers`, `R1 pointer comparison`, `R1 leaks addr`, `misaligned context access`, and program-type-specific accept/reject results for SK_SKB, CGROUP_SKB, and SCHED_CLS.
