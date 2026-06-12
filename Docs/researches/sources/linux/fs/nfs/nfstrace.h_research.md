# Research: sources/linux/fs/nfs/nfstrace.h

## Purpose

`nfstrace.h` defines the tracepoint surface for core NFS client operations. It is not normal runtime logic; it is a trace-event declaration header consumed by Linux tracepoint generation through `TRACE_INCLUDE_FILE nfstrace` and `<trace/define_trace.h>`. The file provides consistent instrumentation for inode cache validation, directory operations, page cache/writeback, read/write PGIO, commit, direct I/O, local I/O, mount option parsing, file-handle translation, and XDR error paths.

## Important APIs/Data Structures

- Trace event classes such as `nfs_inode_event`, `nfs_inode_event_done`, `nfs_update_size_class`, `nfs_inode_range_event`, `nfs_readdir_event`, `nfs_lookup_event`, `nfs_directory_event`, `nfs_folio_event`, `nfs_kiocb_event`, `nfs_page_class`, `nfs_page_error_class`, `nfs_direct_req_class`, `nfs_local_dio_class`, and `nfs_xdr_event`.
- Concrete tracepoints are emitted with `DEFINE_EVENT()` wrappers and `TRACE_EVENT()` declarations, for example `nfs_pgio_error`, `nfs_initiate_read`, `nfs_readpage_done`, `nfs_initiate_write`, `nfs_writeback_done`, `nfs_initiate_commit`, and `nfs_commit_done`.
- Formatting helpers `nfs_show_cache_validity`, `nfs_show_nfsi_flags`, `nfs_show_wb_flags`, and `nfs_show_direct_req_flags` translate internal bit fields into readable strings in trace output.
- Event payloads repeatedly capture `dev_t`, NFS file handle hashes, file IDs, offsets, byte counts, error/status values, inode versions, file sizes, cache-validity bits, writeback flags, commit verifiers, and RPC task status.

## Control Flow

The header follows the kernel tracepoint pattern: it declares event schemas with `TP_PROTO`, `TP_ARGS`, `TP_STRUCT__entry`, `TP_fast_assign`, and `TP_printk`. There is no direct control flow beyond macro expansion. Runtime code in other NFS files calls generated functions such as `trace_nfs_pgio_error()`; the trace subsystem evaluates enabled tracepoints, fills the declared fields, and formats them using the `TP_printk` strings.

## Dependencies

The file depends on `linux/tracepoint.h`, `linux/iversion.h`, and trace formatting helpers from `trace/misc/fs.h`, `trace/misc/nfs.h`, and `trace/misc/sunrpc.h`. Its event bodies reference NFS and VFS structures including `struct inode`, `struct nfs_inode`, `struct nfs_pgio_header`, `struct nfs_page`, `struct nfs_commit_data`, `struct nfs_direct_req`, and RPC task state. It also relies on helper macros/functions such as `NFS_I()`, `NFS_FILEID()`, `nfs_fhandle_hash()`, `inode_peek_iversion_raw()`, `i_size_read()`, `req_offset()`, `show_nfs_status()`, `show_nfs_stable_how()`, and `show_nfs4_verifier()`.

## Integration Points

`pagelist.c` uses `trace_nfs_pgio_error()` when shrinking the good-byte range after a PGIO error. The NFS read, write, commit, direct-I/O, local-I/O, directory, lookup, open/create, mount, and XDR code paths in the surrounding NFS client can include this header to publish structured trace data. Because this header names the trace system `nfs`, generated events appear under the NFS trace namespace and provide a shared diagnostic vocabulary across ordinary NFS and pNFS I/O paths.

## Risks

Tracepoint field extraction runs in the caller context, so event bodies must not dereference stale pointers or assume optional fields are non-NULL. Several events derive inode state through `NFS_I(inode)` and file handles through either request arguments or inode fallbacks; changes to surrounding structures must keep those assumptions valid. The formatting helpers expose internal bit definitions, so new cache, inode, or writeback flags need corresponding updates or traces become harder to interpret. Trace headers are macro-sensitive: include guards, `TRACE_HEADER_MULTI_READ`, `TRACE_INCLUDE_PATH`, and `TRACE_INCLUDE_FILE` must remain correct or trace generation can fail at build time.

## Test/Build Signals

Build signals are tracepoint compilation and successful generation of `trace_nfs_*` call sites. Compile failures usually show up as missing struct fields, bad helper declarations, or trace macro expansion errors. Runtime signals are readable entries under the kernel tracing NFS event namespace and coherent output for PGIO, writeback, commit, mount, lookup, and inode-cache events. There are no standalone unit tests in this file; validation comes from building NFS with tracing enabled and exercising representative NFS client operations while checking trace output.
