# Research: sources/linux/tools/testing/selftests/bpf/verifier/calls.c

## Purpose
This large verifier fragment covers BPF-to-BPF calls, kfunc call validation, subprogram control flow, stack depth accounting, argument passing, return typing, pointer liveness across frames, and packet/map pointer propagation. It is the main call-boundary stress suite among the listed files.

## Important APIs/Data Structures
The file uses raw pseudo-call encodings, `BPF_CALL_REL`, helper calls such as `map_lookup_elem`, `get_prandom_u32`, `ktime_get_ns`, `ringbuf_reserve`, and `tcp_raw_gen_syncookie_ipv4`, and metadata including `.prog_type`, `.fixup_map_hash_8b`, `.fixup_map_hash_48b`, `.fixup_map_ringbuf`, `.fixup_kfunc_btf_id`, `.result_unpriv`, `.flags`, and `.retval`.

## Control Flow
Early tests reject invalid or unreachable kfunc patterns, invalid kfunc argument types, bad release-kfunc offsets, and freplace metadata omissions. The middle section exercises subprogram calls: basic sanity, unprivileged restrictions, division by zero in callees, multiple return types, recursion, invalid jump/call targets, fallthrough, calls into `ld_imm64`, and `ld_abs` interaction. Later tests stress stack depth over two and three frames, caller/callee stack writes, stack spills, ambiguous returns, map-value nullable refinement, packet-pointer spills, cross-frame pruning, liveness propagation, and reference-object arguments.

## Dependencies
The file depends on verifier subprogram discovery, call graph validation, stack-depth limits, helper/kfunc prototypes, map fixup infrastructure, packet pointer direct-access support, and program types such as XDP, SCHED_CLS, SOCKET_FILTER, CGROUP_SKB, and tracing/freplace-related metadata.

## Integration Points
It is a central integration point between verifier call graph analysis and almost every register-state domain: stack, context, packet, map value, nullable pointer, BTF ID pointer, reference, and scalar state. Failures here often indicate cross-frame state propagation regressions.

## Risks
Diagnostic strings and failure ordering are fragile because many tests intentionally combine multiple invalid properties. Stack-depth and pruning tests are also sensitive to verifier heuristics and state equivalence changes.

## Test/Build Signals
Expected signals include many accepted call patterns, unprivileged rejections for subprogram use, rejections for recursive or malformed calls, `combined stack` and `call stack` errors, `cannot spill`, `cannot return stack pointer`, map-value access errors, packet access errors, cross-frame `!read_ok`, `R8 invalid mem access 'map_value_or_null'`, and `more than one arg with ref_obj_id`.
