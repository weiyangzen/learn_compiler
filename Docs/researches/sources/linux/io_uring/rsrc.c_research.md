# Research: sources/linux/io_uring/rsrc.c

## Purpose
Manages registered io_uring resources: fixed files, fixed user buffers, kernel bvec buffers for commands, resource tags, resource-node lifetime, memory accounting, fixed-buffer import, files-update operations, and buffer-table cloning.

## Important APIs/Data Structures
`struct io_rsrc_update` stores async files-update SQE state. Core exported APIs include `io_rsrc_cache_init/free`, `io_rsrc_node_alloc`, `io_free_rsrc_node`, `io_rsrc_data_alloc/free`, `io_sqe_files_register/unregister`, `io_sqe_buffers_register/unregister`, `io_register_rsrc`, `io_register_rsrc_update`, `io_files_update_prep`, `io_files_update`, `io_import_reg_buf`, `io_import_reg_vec`, `io_prep_reg_iovec`, `io_find_buf_node`, and memory accounting helpers. `io_buffer_register_bvec` and `io_buffer_unregister_bvec` are exported to GPL modules.

## Control Flow
Registration allocates resource arrays, copies fds or iovecs from userspace, validates tags, installs `io_rsrc_node` entries, and rolls back on failure. Buffer registration pins pages, optionally coalesces huge-folio mappings, accounts locked memory, builds bvec arrays, and stores `io_mapped_ubuf`. Updates replace table entries under `uring_lock`; async file update can allocate the next free fixed-file slot and copy the chosen index back. Import validates requested fixed-buffer ranges and constructs bvec iterators, including multi-iovec fixed-buffer imports.

## Dependencies
Depends on fixed-file table helpers, memory mapping helpers, VFS file refs, page pinning/unpinning, bvec/iov_iter APIs, io_uring command types, and register/openclose interfaces.

## Integration Points
`rw.c` and `uring_cmd.c` import registered buffers for data transfer. `openclose.c` and filetable helpers install/remove fixed files. `register.c` dispatches registration and update operations here.

## Risks
Resource lifetime is complex: node refs, tags, pinned pages, memory accounting, sparse entries, and cloned buffer refs must balance. Range validation and array-index nospec handling are security-sensitive. Partial registration/update failures must not leak fds, pages, tags, or fixed-table entries.

## Test/Build Signals
Build should cover GPL exports, fixed buffer import, and filetable integration. Runtime signals include register/unregister files and buffers, sparse/tagged resources, files update with allocated index, fixed read/write, huge-page buffers, cloned buffers across rings, kernel bvec registration, and memory-limit failure paths.
