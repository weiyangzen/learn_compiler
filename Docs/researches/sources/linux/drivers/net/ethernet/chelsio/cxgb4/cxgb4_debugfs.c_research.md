# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cxgb4_debugfs.c

## Purpose
`cxgb4_debugfs.c` builds the cxgb4 adapter debugfs surface. It exposes firmware logs, mailboxes, logic analyzers, RSS state, MPS tables, memory windows, queue state, DCB state, crypto/TLS counters, TP statistics, and a few writable diagnostics controls for support and debugging.

## Important APIs/Data Structures
- `seq_open_tab()` and the local `seq_tab` operations implement reusable table-backed `seq_file` output.
- `struct t4_debugfs_entry` arrays in `t4_setup_debugfs()` map debugfs file names to file operations and small per-file data offsets.
- Logic analyzer file operations cover CIM LA, PIF LA, MA LA, TP LA, and ULPRX LA, backed by `t4_cim_read_*()`, `t4_tp_read_la()`, and `t4_ulprx_read_la()`.
- Firmware/device diagnostics include `devlog_fops`, `mboxlog_fops`, `mbox_debugfs_fops`, `mps_trc_debugfs_fops`, `mps_tcam_debugfs_fops`, `flash_debugfs_fops`, `mem_debugfs_fops`, and `meminfo_fops`.
- RSS debug nodes include `rss`, `rss_config`, `rss_key`, `rss_pf_config`, and `rss_vf_config`.
- Queue and resource reporting is centered on `sge_qinfo_show()`, `sge_queue_entries()`, and `resources_show()`.
- Conditional sections expose `dcb_info` for `CONFIG_CHELSIO_T4_DCB`, `clip_tbl` for IPv6, and TLS/IPsec details when the matching crypto configs are enabled.

## Control Flow
`t4_setup_debugfs()` registers a common list of T4 debugfs files, appends T5+ OBQ entries for newer chips, creates memory-region files based on hardware memory-enable registers, and finally adds flash and boolean controls. Most read paths snapshot adapter state during `open`, store it in `seq_file` private data, and format rows during `read`. Some entries read live registers or firmware state in the show callback.

Writable paths parse user input and update hardware or driver state: `tp_la_write()` changes the TP LA mask, `pm_stats_clear()` clears PM counters, `mbox_write()` writes raw mailbox flits when owned by the host, `mps_trc_write()` parses and applies trace filters, `rss_key_write()` programs the RSS key, and `blocked_fl_write()` updates the blocked free-list bitmap.

## Dependencies
The file depends on core debugfs/seq_file helpers and many cxgb4 internal APIs from `cxgb4.h`, register definitions, firmware API structures, clip/L2T tables, cudbg memory descriptors, and mqprio structures. It relies heavily on adapter fields such as `params`, `sge`, `tids`, `port[]`, `mbox_log`, memory-window locks, statistics locks, and optional DCB/TLS/IPsec state.

## Integration Points
Debugfs files are created under `adap->debugfs_root` and are primarily consumed by developers, support tools, and diagnostics workflows. Several outputs mirror state owned by other cxgb4 subsystems: DCB cache from `cxgb4_dcb.c`, SGE queue structures from queue setup, ULD queues guarded by `uld_mutex`, filter/MPS state from firmware registers, and cudbg memory-region data. `mem_open()` is declared in the header so the flash file can share memory-window setup.

## Risks
Many outputs touch live hardware registers and firmware mailboxes; reads can fail or reflect transient state. `mboxlog_show()` explicitly avoids locking and may show partially updated mailbox log entries. Raw mailbox and trace-filter writes are powerful debug controls and rely on strict parsing plus file permissions. Memory reads allocate buffers proportional to user read size and lock the memory window while accessing firmware memory. Queue reporting crosses several optional subsystems and must keep entry-count logic synchronized with the display dispatch order.

## Test/Build Signals
Build coverage should include configurations with and without DCB, IPv6, TLS, and IPsec. Runtime validation includes successful `t4_setup_debugfs()` creation, readable common files (`clk`, `devlog`, `mboxlog`, `rss_config`, `sge_qinfo`, `meminfo`, `tp_stats`), chip-specific memory files matching enabled memory regions, writable diagnostics returning expected errors for malformed input, and no lockdep or sleep-in-atomic warnings when reading queue, memory, and firmware-log nodes.
