# Research: sources/linux/fs/xfs/libxfs/xfs_attr_leaf.h

## Purpose

This header declares the in-core attr leaf header structure and the shortform, leaf, tree-growth, tree-shrink, verifier, and utility routines implemented for XFS attribute fork formats.

## Important APIs/Data Structures

- `struct xfs_attr3_icleaf_hdr` mirrors the on-disk attr leaf header in host-endian form. Its `firstused` field is 32-bit even though the on-disk field is 16-bit, allowing 64 KiB attr block sizes to be represented safely.
- Shortform declarations cover creation, replacement, addition, lookup/get, conversion to leaf, removal, fit checks, verification, and attr fork removal.
- Leaf declarations cover conversion to node, conversion to shortform, incomplete flag mutation, leaf split, lookup, getvalue, add, remove, and list iteration.
- Shrink declarations cover leaf initialization, too-small checks, and unbalancing into a sibling leaf.
- Utility declarations include last-hash extraction, leaf ordering, new-entry sizing, verified reads, header conversion, and header checking.

## Control Flow

The prototypes reflect the major attr storage transitions. Shortform routines operate on inline attr fork data. Leaf routines operate on one attr block or on leaf blocks inside a node tree. Growth routines split leaf blocks and convert a single leaf to a node-root-plus-leaf tree. Shrink routines decide whether to join sibling leaves or collapse a leaf back to shortform.

## Dependencies

The header forward-declares attr list context, da args/state blocks, inode, and transaction types. It relies on on-disk structures and constants from XFS attr/da format headers, particularly `XFS_ATTR_LEAF_MAPSIZE`, leaf entry formats, and leaf magic values.

## Integration Points

`xfs_attr.c` uses these declarations to dispatch format-specific attr operations. Da-btree code uses split, too-small, and unbalance hooks when growing or shrinking node-format attr trees. Buffer IO code uses the read and verifier helpers to attach `xfs_attr3_leaf_buf_ops` behavior indirectly through `xfs_attr3_leaf_read`.

## Risks

Consumers must distinguish single-leaf attr forks from node-format trees carefully because remote value blocks can make a fork occupy multiple blocks even when the name index remains a single leaf. The header exposes functions that assume caller-owned locks, initialized `xfs_da_args`, and valid transaction context. Misusing header conversion or fit helpers can corrupt attr fork format transitions.

## Test/Build Signals

Build signals include clean compilation of all attr, da-btree, and verifier users against these prototypes. Runtime coverage should exercise all declared format transitions, leaf buffer verification, shortform fit decisions, list iteration, and incomplete flag operations in both CRC and non-CRC filesystem formats.
