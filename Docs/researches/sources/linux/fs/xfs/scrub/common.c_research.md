# Research: sources/linux/fs/xfs/scrub/common.c

## Purpose
`common.c` supplies shared infrastructure for XFS online scrub: error-to-flag translation, corruption/preen/warning markers, transaction allocation, AG and realtime-group locking, btree cursor setup, inode acquisition and locking, metadata inode checks, filesystem hook enabling, and helper queries used by many scrubbers.

## Important APIs/Data Structures
- Error helpers: `xchk_process_error`, `xchk_process_rt_error`, `xchk_fblock_process_error`, xref variants.
- Flag helpers: `xchk_set_corrupt`, block/inode/file-block corrupt and preen markers, warning markers, incomplete marker, quota corruption marker under `CONFIG_XFS_QUOTA`.
- AG helpers: `xchk_ag_read_headers`, `xchk_perag_drain_and_lock`, `xchk_ag_btcur_init`, `xchk_ag_btcur_free`, `xchk_ag_init`, `xchk_ag_free`.
- Realtime helpers under `CONFIG_XFS_RT`: `xchk_rtgroup_init`, `xchk_rtgroup_lock`, cursor cleanup, unlock/free.
- Transaction/setup helpers: `xchk_trans_alloc`, `xchk_trans_alloc_empty`, `xchk_trans_cancel`, `xchk_setup_fs`, `xchk_setup_rt`, `xchk_setup_ag_btree`.
- Inode helpers: `xchk_iget`, `xchk_iget_agi`, `xchk_iget_for_scrubbing`, `xchk_install_*_inode`, `xchk_irele`, `xchk_setup_inode_contents`, `xchk_ilock`, `xchk_iunlock`.
- Other helpers: `xchk_should_check_xref`, `xchk_buffer_recheck`, `xchk_metadata_inode_forks`, `xchk_fsgates_enable`, `xchk_inode_is_allocated`, root/dirtree predicates, `xchk_inode_count_blocks`.

## Control Flow
Scrub setup usually allocates a transaction, obtains inode or AG/rtgroup resources, initializes cursors, and records held locks in `sc`. Operational helpers convert verifier errors into scrub flags and return false so callers stop the current check cleanly, while runtime errors remain return codes. AG and rtgroup setup loops may drop locks and wait for intent chains to drain if scrub gates are enabled.

Inode setup first safely resolves the target inode, adjusts temporary directory tree state for repairs, locks IOLOCK, allocates a transaction, attaches dquots if repair could run, then locks ILOCK. Teardown is handled by scrub core using the recorded state.

## Dependencies
This file touches most XFS metadata subsystems: allocation/inode/refcount/rmap btrees, transactions, log/AIL, inode cache, quota, directory/attribute formats, realtime metadata, reflink, exchange mappings, repair helpers, health state, tempfile repair support, and tracepoints.

## Integration Points
Nearly every scrubber calls these setup, error, flag, locking, and xref helpers. `xchk_fsgates_enable()` integrates scrub/repair with live hooks for deferred-op drains, quotas, directory updates, and rmap updates. `xchk_metadata_inode_forks()` invokes subordinate scrubbers through `xchk_scrub_create_subord`.

## Risks
Lock ordering is central: AGI before AGF, IOLOCK before transaction/ILOCK for inode contents, and rtgroup metadata locks around cursor setup. Misusing these helpers can deadlock or produce inconsistent cross-reference results. Error helpers deliberately clear verifier errors after setting flags, so callers must honor the boolean return. `xchk_inode_is_allocated()` relies on AGI locking and RCU assumptions to interpret incore inode state.

## Test/Build Signals
Compile-time signals include configurations with and without quota and realtime support. Runtime tests should cover verifier errors, xref failures, intent-drain retries, AG header read failures, inode-number races, metadata inode fork checks, and buffer verifier rechecks. Tracepoints from this file are the primary signal for scrub flag locations and setup failures.
