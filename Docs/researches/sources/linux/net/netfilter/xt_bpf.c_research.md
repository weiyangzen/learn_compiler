# Research: sources/linux/net/netfilter/xt_bpf.c

## Purpose
`xt_bpf.c` implements the `bpf` match, allowing xtables rules to evaluate socket-filter BPF programs against packets.

## Important APIs/Data Structures
Revision 0 uses `struct xt_bpf_info` with embedded classic BPF bytecode. Revision 1 uses `struct xt_bpf_info_v1`, supporting bytecode, program fd, or pinned path modes. The hidden `filter` pointer stores a `struct bpf_prog *`.

## Control Flow
Checkentry creates or obtains a socket-filter BPF program: bytecode via `bpf_prog_create()`, fd via `bpf_prog_get_type()`, or pinned path via `bpf_prog_get_type_path()`. Runtime runs the program with `bpf_prog_run()` for revision 0 or `bpf_prog_run_save_cb()` for revision 1. Destroy releases the program with `bpf_prog_destroy()`.

## Dependencies
The file depends on x_tables, Linux BPF/filter APIs, syscall fd handling, skb access, and pinned BPF object lookup.

## Integration Points
It registers `bpf` revisions 0 and 1 for `NFPROTO_UNSPEC`, with `usersize` hiding the kernel program pointer from userspace.

## Risks
Bytecode length and pinned path termination are essential validation. Program type must be `BPF_PROG_TYPE_SOCKET_FILTER`. Program lifetime is tied to match destroy.

## Test/Build Signals
Build with BPF support. Test valid and invalid bytecode, fd mode, pinned path mode, invalid modes, path length boundary, program return inversion via xtables core, and destroy-time program release.
