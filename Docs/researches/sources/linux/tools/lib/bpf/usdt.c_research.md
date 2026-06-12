# Research: sources/linux/tools/lib/bpf/usdt.c

## Purpose
Implements libbpf's user-space USDT attachment manager: discovers SystemTap note probes in ELF files, parses argument specifications, allocates BPF-side spec IDs, populates support maps, and attaches one or more uprobes.

## Important APIs/Data Structures
Primary API is `usdt_manager_new`, `usdt_manager_free`, and `usdt_manager_attach_usdt`. Key data structures are `struct usdt_manager`, `struct usdt_note`, `struct usdt_target`, `struct usdt_spec`, `struct usdt_arg_spec`, and `struct bpf_link_usdt`. The `usdt_spec` layout mirrors `usdt.bpf.h`.

## Control Flow
Manager creation finds required support maps and probes kernel features for BPF cookies, semaphore refcounts, uprobe multi links, and uprobe syscall support. Attachment opens and validates the ELF, normalizes PID, scans `.note.stapsdt`, translates note addresses to file offsets, optionally resolves shared-library VMAs for no-cookie kernels, handles semaphore offsets, parses each argument spec, deduplicates specs per attachment, updates spec and IP maps, and attaches either one uprobe-multi link or individual uprobe links. Detach destroys links, removes IP mappings when needed, and returns spec IDs to a free list.

## Dependencies
Depends on libelf/gelf, `/proc/<pid>/maps`, BPF map/update APIs, libbpf program attach APIs, kernel feature detection, `hashmap`, and architecture-specific `struct pt_regs` layouts.

## Integration Points
Called by `bpf_program__attach_usdt`-style paths and skeleton auto-attach. Coordinates with BPF programs that include `usdt.bpf.h`.

## Risks
Address translation across ET_EXEC, ET_DYN, prelink, containers, and no-cookie kernels is fragile. Semaphore support is kernel-dependent. Argument parsing is architecture-specific and only supports recognized common forms. Spec-ID reuse must stay consistent with map contents and link lifetime.

## Test/Build Signals
Build requires libelf and arch ptrace register definitions. Tests should cover ELF validation, missing notes/maps, semaphores, shared libraries with and without PID, cookie/no-cookie paths, uprobe multi fallback, spec deduplication, detach cleanup, and per-arch argument parsing.
