# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/xdp_link.c

## Purpose
Tests BPF link semantics for XDP, especially interactions between legacy program attach and link-based attach/update/detach.

## Important APIs/Data Structures
Uses `test_xdp_link` skeletons, `bpf_xdp_attach`, `bpf_xdp_detach`, `bpf_program__attach_xdp`, `bpf_link__update_program`, `bpf_link__detach`, `bpf_link_get_info_by_fd`, `struct bpf_link_info`, and `struct bpf_prog_info`.

## Control Flow
The test loads two skeleton instances, records program IDs, attaches one program through legacy API, verifies a BPF link cannot replace it, detaches it, attaches through BPF link, verifies legacy replace/detach cannot override an active link, switches to a second link after destroying the first, updates the link back to program one, validates link info, rejects update to a TC program, and checks link info after detach.

## Dependencies
Depends on `test_progs.h`, `uapi/linux/if_link.h`, `test_xdp_link.skel.h`, and loopback ifindex 1.

## Integration Points
Integrates XDP link lifecycle with legacy XDP APIs and kernel link-info introspection.

## Risks
Requires loopback XDP state to be clean. Program type mismatch rejection must remain stable.

## Test/Build Signals
Success includes expected attach/update/detach failures and successes, queried program IDs matching active attachments, link info type `BPF_LINK_TYPE_XDP`, correct ifindex while attached, and zero ifindex after detach.
