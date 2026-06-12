# Research: sources/linux/include/uapi/linux/io_uring/bpf_filter.h

## Purpose
Defines experimental io_uring BPF filter context, filter descriptor, and BPF registration structures for filtering io_uring operations.

## Important APIs/Data Structures
This UAPI header exposes include guard `LINUX_IO_URING_BPF_FILTER_H`, 0 object-like macros, 0 function-like macros, 3 named struct/union declarations, 2 enum declarations. Named structures/unions: `io_uring_bpf_ctx`, `io_uring_bpf_filter`, `io_uring_bpf`. Enum namespaces: `<anonymous>`, `<anonymous>`. Function-like helper macros: none. Dominant constant families: none.

Representative constants and aliases:
- No object-like constants are defined locally.

## Control Flow
A filter program observes io_uring_bpf_ctx fields and returns action codes such as allow/deny; user space registers filter metadata through the exported structures.

For compiler-facing analysis, the only direct execution-like behavior is preprocessing: include guards select one definition set, `#include` directives pull in prerequisite type/ioctl/socket definitions, and macros or enum ordinals become constants consumed by kernel and user-space code.

## Dependencies
Direct includes: `<linux/types.h>`. These dependencies provide fixed-width integer types, socket address families, byte-order helpers, ioctl encoders, or neighboring protocol structures needed for the exported ABI. The report was prepared from this listed source file and its literal include list only.

## Integration Points
io_uring registration paths, BPF program loading/attachment, and security or policy tooling would consume these definitions.

Because this file is under `include/uapi`, its values are part of the kernel-user boundary. Consumers should treat structure layout, ioctl/netlink/socket option numbers, enum ordinals, and macro values as compatibility-sensitive.

## Risks
The ABI exposes operation context to BPF; field stability, action semantics, and policy bypass behavior are the main risks.

General UAPI risks also apply: padding and alignment must remain stable, values may be sparse or reserved for compatibility, and new constants should be appended in the correct namespace rather than renumbering existing entries.

## Test/Build Signals
io_uring BPF registration tests, verifier compatibility, and compile checks against linux/types.h are relevant. Additional low-level signals are successful UAPI header export, C compilation in both kernel and user-space include contexts, and cross-architecture checks for any structures or ioctl numbers encoded by this header.
