# Research: sources/linux/fs/xfs/scrub/common.h

## Purpose
`common.h` is the shared declaration surface for XFS scrub helpers. It defines setup routines, error/flag helpers, lock helpers, AG/rtgroup context management, inode acquisition helpers, repair predicates, and small inline policies used throughout scrub and repair code.

## Important APIs/Data Structures
- Transaction declarations: `xchk_trans_alloc`, `xchk_trans_alloc_empty`, `xchk_trans_cancel`.
- Error and flag declarations for block, inode, file block, xref, warning, preen, incomplete, and quota checks.
- Setup declarations for filesystem, AG btrees, inodes, directories, xattrs, symlinks, parent pointers, directory tree, quotas, realtime metadata, counters, and nlinks.
- AG/rtgroup resource helpers and `xchk_ag_init_existing` / `xchk_rtgroup_init_existing` wrappers that turn missing referenced groups into corruption.
- Inode helpers such as `xchk_iget_safe`, `xchk_iget_for_scrubbing`, `xchk_setup_inode_contents`, lock wrappers, and reference release.
- Policy inlines: `xchk_skip_xref`, `xchk_needs_repair`, `xchk_could_repair`, `xchk_need_intent_drain`.
- Directory/root predicates and block-count helper declarations.

## Control Flow
The header guides scrubber setup by exposing a standard setup function per scrub type and a common sequence for resource acquisition. Feature-gated inline fallbacks map unsupported realtime or quota scrubbers to `xchk_setup_nothing`, causing unsupported setups to return `-ENOENT`.

## Dependencies
The declarations depend on core XFS types including scrub metadata, mount, inode, transaction, btree cursor, buffers, AG and rtgroup identifiers, and quota types. The header is used by both checking and repair files.

## Integration Points
Every scrubber that needs common setup, flagging, xref decisions, inode locking, or AG/rtgroup state includes this file. Repair code uses `xchk_could_repair` and setup declarations to decide whether to create staging structures before normal scrub setup continues.

## Risks
Inline predicates encode scrub policy, especially when xrefs should be skipped and when repair is allowed. A caller that bypasses these helpers can report inconsistent scrub flags or run xrefs after known corruption. Conditional fallbacks must match Kconfig behavior so unsupported scrub types fail predictably.

## Test/Build Signals
Build signals are strongest across matrix builds for quota and realtime enabled/disabled. Header ABI changes should be tested by compiling all scrub and repair translation units. Runtime behavior is validated indirectly by each scrub type reaching the expected setup helper and flagging repair needs consistently.
