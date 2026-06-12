# Research: sources/linux/fs/ocfs2/export.h

## Purpose

`export.h` declares the OCFS2 NFS export operation table. It is a small boundary header that lets mount/superblock code register OCFS2's file-handle encoding and decoding behavior without depending on the implementation details in `export.c`.

## Important APIs/Data Structures

- Includes `<linux/exportfs.h>` for `struct export_operations`.
- Declares `extern const struct export_operations ocfs2_export_ops`.

## Control Flow

There is no executable control flow in this header. Consumers include the header and assign or reference `ocfs2_export_ops` when configuring filesystem export support.

## Dependencies

The only direct dependency is the Linux exportfs API. The implementation behind the declaration depends on OCFS2 inode, directory, allocation, and DLM helpers, but those are intentionally not exposed by this header.

## Integration Points

This header connects `export.c` to superblock registration code. It also indirectly connects NFS clients to OCFS2's inode identity model, because the declared operation table provides `encode_fh`, `fh_to_dentry`, `fh_to_parent`, and `get_parent`.

## Risks

The header has little internal risk, but changing the symbol name or type would break the filesystem's export registration. Including broader OCFS2 headers here would increase compile-time coupling and should be avoided.

## Test/Build Signals

Successful OCFS2 builds that include NFS export support validate this declaration. Runtime validation is covered by mounting OCFS2 as an exported filesystem and confirming that NFS clients can resolve file handles and parent directories.
