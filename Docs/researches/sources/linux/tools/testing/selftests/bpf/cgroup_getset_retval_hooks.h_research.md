# Research: sources/linux/tools/testing/selftests/bpf/cgroup_getset_retval_hooks.h

## Purpose
Enumerates cgroup hook metadata for get/set return-value selftests through repeated macro expansion.

## Important APIs/data structures
Invokes `BPF_RETVAL_HOOK(name, section, ctx_type, default_ret)` for many cgroup program sections such as skb ingress/egress, sock_create, sock_ops, bind/connect, sendmsg/recvmsg, sockopt, names, and sock_release.

## Control flow
Header has no include guard by design for macro-list reuse. The including file defines `BPF_RETVAL_HOOK` before inclusion to generate code or data.

## Dependencies
Depends on the includer to define `BPF_RETVAL_HOOK` and relevant context type names.

## Integration points
Central source of truth for tests covering cgroup return-value get/set behavior across hooks.

## Risks
Missing or incompatible macro definitions cause compile failures. Adding hooks changes every macro expansion consumer.

## Test/build signals
Consumers compile generated cases for all listed hooks and run cgroup attach/return-value tests.
