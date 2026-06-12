# Research: sources/linux/fs/jfs/jfs_btree.h

## Purpose
This header defines common JFS B+-tree page, flag, metapage, and traversal-stack helpers shared by directory trees and extent trees. It abstracts the distinction between inline root pages stored in the inode and non-root pages stored in metapages.

## Important APIs/Data Structures
Important definitions include B-tree page flags (`BT_ROOT`, `BT_LEAF`, `BT_INTERNAL`, `BT_RIGHTMOST`, `BT_LEFTMOST`), operation ordering flags (`BT_LOOKUP`, `BT_INSERT`, `BT_DELETE`), `struct btframe`, and `struct btstack`. Macros include `BT_IS_ROOT`, `BT_PAGE`, `BT_GETPAGE`, `BT_MARK_DIRTY`, `BT_PUTPAGE`, `BT_CLR`, `BT_PUSH`, `BT_POP`, `BT_STACK`, `BT_GETSEARCH`, and `BT_PUTSEARCH`.

## Control Flow
Tree users initialize a stack with `BT_CLR`, push traversal frames while descending with `BT_PUSH`, retrieve the leaf page and index through `BT_GETSEARCH`, and release pages with `BT_PUTSEARCH` or `BT_PUTPAGE`. `BT_GETPAGE` returns either the inode-resident root or reads a metapage for non-root block numbers.

## Dependencies
The macros depend on JFS inode state (`JFS_IP(IP)->ROOT`, `bxflag`), metapage APIs (`read_metapage`, `release_metapage`, `mark_metapage_dirty`), inode dirtying, `COMMIT_PAGE`, `MAXTREEHEIGHT`, and JFS debug/error helpers.

## Integration Points
Directory and extent tree implementations include this header to share traversal and page-access mechanics. It interfaces with transaction/writeback through dirty marking of either in-inode roots or metapages.

## Risks
The macros evaluate arguments multiple times and rely on caller-supplied variables, so misuse can introduce subtle bugs. `BT_STACK_FULL` must prevent stack overflow; `BT_PUSH` asserts but does not recover. Root-page handling through synthetic metapage-like `bxflag` depends on `BT_IS_ROOT` semantics staying aligned with commit flags.

## Test/Build Signals
Build coverage comes from dtree and xtree users. Runtime signals include successful directory lookup/insert/delete and extent lookup/insert/truncate across inline-root and external-page trees, plus dirty metadata reaching the journal.
