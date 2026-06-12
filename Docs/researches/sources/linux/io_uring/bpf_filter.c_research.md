# Research: sources/linux/io_uring/bpf_filter.c

## Purpose
`bpf_filter.c` implements classic BPF request filters for io_uring restrictions. Filters can allow or deny SQE execution by opcode and request context.

## Important APIs/Data Structures
`struct io_bpf_filter` holds a refcount, `struct bpf_prog *`, and linked-list pointer. `dummy_filter` represents deny-all for an opcode. `io_uring_bpf_ctx` is populated from `struct io_kiocb` before executing filters. Public functions include `__io_uring_run_bpf_filters()`, `io_register_bpf_filter()`, `io_put_bpf_filters()`, and `io_bpf_filter_clone()`.

## Control Flow
Registration imports and validates `struct io_uring_bpf` from userspace, checks opcode/PDU sizes and flags, creates a BPF program with a restricted classic-BPF validator, allocates or copy-on-writes the filter table, then prepends the filter to the opcode list. Runtime filtering RCU-loads the opcode filter chain, populates context, and denies with `-EACCES` if any filter returns zero or a dummy deny filter is hit.

## Dependencies
The implementation depends on io_uring operation definitions for opcode and PDU metadata, BPF program creation/destruction, RCU, refcounts, spinlocks, and UAPI `linux/io_uring/bpf_filter.h`.

## Integration Points
Restriction registration paths call `io_register_bpf_filter()`. Request initialization/execution calls `io_uring_run_bpf_filters()` via the header wrapper. Clone and put functions integrate with restriction lifetime management.

## Risks
Filter lifetime is subtle: lists are shared by refcount, cloned by copy-on-write, and freed after RCU grace periods. The classic-BPF validator must prevent packet-style memory access and enforce context bounds. `DENY_REST` installs dummy filters for unregistered opcodes, so ordering and table mutation must be correct.

## Test/Build Signals
Build requires `CONFIG_IO_URING_BPF`. Runtime tests should cover filter allow/deny, stacked filters, size strictness, `DENY_REST`, cloning restrictions, and unregister/free races.
