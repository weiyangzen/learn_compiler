# Research: sources/linux/fs/xfs/libxfs/xfs_dir2_priv.h

## Purpose

`xfs_dir2_priv.h` is the private coordination header for XFS dir2 internals. It defines shared in-core header abstractions, declares private entry points across dir2 block, data, leaf, node, shortform, readdir, and name-comparison files, and provides inline size calculations for data-format directory entries.

This header is not a standalone implementation. Its purpose is to keep the different directory format modules interoperable while hiding v2/v3 on-disk layout differences behind common in-core structures and helper prototypes.

## Important APIs And Data Structures

- `struct xfs_dir3_icleaf_hdr` stores decoded leaf header fields plus a pointer to on-disk leaf entries.
- `struct xfs_dir3_icfree_hdr` stores decoded free-space block header fields plus a pointer to on-disk best-free entries.
- Data helpers declared here include bestfree access, ftype access, verifier/read/init functions, and free-space insertion.
- Leaf helpers declared here include leaf header decode/encode, leaf reads, format conversion, compaction, entry logging, lookup/add/remove/replace, hash search, and node-to-leaf conversion.
- Node helpers declared here include free header decode, leaf-to-node conversion, leafn lookup/split/join callbacks, node add/lookup/remove/replace, trimming, and free-block reading.
- Shortform helpers declared here expose inode and filetype accessors, conversion sizing, shortform create/add/lookup/remove/replace, verification, and entry sizing.
- Inline `xfs_dir2_data_unusedsize` and `xfs_dir2_data_entsize` centralize alignment and optional filetype size calculations for data-block records.

## Control Flow

This header shapes control flow through declarations rather than executable logic. Directory operations can dispatch among shortform, block, leaf, and node implementations while sharing `xfs_da_args` and `xfs_da_state` state. Format conversion paths rely on prototypes here to call from one format file into another, for example block-to-leaf, leaf-to-node, node-to-leaf, block-to-shortform, and shortform-to-block.

The inline data-entry size helpers are used by allocation and verification paths to compute record lengths consistently. Because optional filetype bytes are feature-dependent, these helpers are an important layout contract across all directory formats.

## Dependencies

The header assumes XFS core types from surrounding includes: `xfs_mount`, `xfs_inode`, `xfs_trans`, `xfs_buf`, `xfs_da_args`, `xfs_da_state`, `xfs_name`, and on-disk directory structures. It also depends on feature predicates such as `xfs_has_ftype` and alignment constants such as `XFS_DIR2_DATA_ALIGN`.

## Integration Points

All listed dir2 implementation files use this header as their private interface. It connects directory buffer verifiers, transaction logging helpers, data-block allocators, leaf and node btree callbacks, shortform conversion, and readdir. It also exposes case-insensitive hash and comparison hooks used by lookup paths.

## Risks

Prototype drift here can break format modules at build time, but subtler risks come from shared layout helpers. Any change to `xfs_dir2_data_entsize` or shortform accessor declarations affects verification, allocation, conversion, and logging boundaries across multiple files. The in-core header structures store pointers to on-disk entry arrays, so callers must not treat them as owning copies.

## Test And Build Signals

The primary build signal is that all dir2 object files compile with matching declarations and no duplicate or missing symbols. Runtime signals should come indirectly from directory operations across all formats and feature combinations, especially filetype-enabled and crc-enabled filesystems. Verification tests should ensure every format module agrees on entry sizes, offsets, and header field encoding.
