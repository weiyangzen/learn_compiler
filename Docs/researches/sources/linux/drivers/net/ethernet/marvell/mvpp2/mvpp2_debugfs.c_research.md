# Research: sources/linux/drivers/net/ethernet/marvell/mvpp2/mvpp2_debugfs.c

## Purpose
`mvpp2_debugfs.c` creates a debugfs interface for inspecting PPv2 parser, classifier, C2, flow-table, per-port filter, and per-flow RSS/hash state. It is diagnostic infrastructure compiled into the `mvpp2` driver by the Makefile.

## Important APIs and Data Structures
- Private debugfs entry wrappers bind debugfs files to parser TIDs, C2 entry ids, classifier flow indexes, flow-table indexes, and per-port flow state.
- `struct mvpp2_dbgfs_entries` stores fixed arrays of all private debugfs backing entries for parser, C2, flow-table, logical flow, and per-port flow files.
- Show callbacks expose flow-table hits, lookup/decision hits, flow type/id, per-port hash options and engine, C2 hits/default RX queue/RSS enable, port VLAN filters, port parser entries, MAC filters, parser lookup id, port map, additional info, header data, SRAM bytes, parser hits, and parser validity.
- Lifecycle functions are `mvpp2_dbgfs_init()`, `mvpp2_dbgfs_cleanup()`, and `mvpp2_dbgfs_exit()`.

## Control Flow
Driver initialization calls `mvpp2_dbgfs_init()`, which creates a global `mvpp2` debugfs root if needed, creates a per-device directory, allocates `priv->dbgfs_entries`, and initializes parser, classifier, per-port, and flow subtrees. Each subtree creation loops across fixed hardware table sizes or the current `priv->port_count`.

Read callbacks run on file reads and reconstruct current hardware/shadow state through parser and classifier helpers. Cleanup removes the per-device subtree recursively and frees backing entries. Driver/module exit removes the global root.

## Dependencies
The file depends on Linux debugfs, seq_file show attributes, allocation, and kernel basics. It includes `mvpp2.h`, `mvpp2_prs.h`, and `mvpp2_cls.h`. It uses classifier helpers from `mvpp2_cls.c` and parser helpers/state declared by the parser header; only their call sites are visible in this subset.

## Integration Points
- `struct mvpp2` supplies `dbgfs_dir`, `dbgfs_entries`, `port_count`, `port_list`, and parser shadow state.
- `struct mvpp2_port` supplies port id, netdev name, and pointer back to shared state.
- Classifier integration reads flow/C2/lookup/flow-table state through public classifier helpers.
- Parser integration reads parser entries from hardware and shadow state through parser helpers and constants.
- Build integration is mandatory with `CONFIG_MVPP2`, as shown by the PPv2 Makefile.

## Risks
- Many debugfs entries are created from fixed hardware table sizes, so initialization can create a large number of files and consume memory for `mvpp2_dbgfs_entries`.
- `debugfs_create_*` return values are not checked consistently; partial debugfs creation failures are mostly detected only by helper return paths, not by every file creation.
- Show callbacks read live hardware/shadow state without local synchronization in this file, so they rely on lower-level helpers or broader driver lifetime rules.
- `mvpp2_dbgfs_exit()` removes only the global root with `debugfs_remove()`, while per-device cleanup uses recursive removal; module/device teardown ordering must prevent stale dentries.
- Backing arrays index by hardware ids and port ids; invalid ids would corrupt the backing-entry selection, though creation loops mostly constrain ranges.

## Test and Build Signals
- Build signals include successful compilation with debugfs, parser, and classifier helper symbols.
- Runtime signals include creation of `/sys/kernel/debug/mvpp2/<device>/` with `parser`, `classifier`, per-port, and `flows` subtrees.
- Diagnostic reads should return stable numeric or hex output for parser validity, hit counters, C2 RSS/default queue state, flow ids/types, hash options, and MAC/VLAN filters.
- Teardown tests should unload/remove devices and verify the debugfs subtree disappears without use-after-free warnings.
