# Research: sources/linux/fs/hfsplus/options.c

## Purpose
Implements HFS+ mount-option defaults, parsing, and display through the Linux fs_context parser. It configures creator/type metadata defaults, ownership/mode defaults, partition/session selection, NLS charset, Unicode decomposition behavior, write barriers, and forced write access.

## Important APIs/Data Structures
Exports `hfsplus_fill_defaults()`, `hfsplus_parse_param()`, and `hfsplus_show_options()`. The `hfs_param_spec[]` table maps option names to parser IDs for `creator`, `type`, `umask`, `uid`, `gid`, `part`, `session`, `nls`, `decompose`/`nodecompose`, `barrier`/`nobarrier`, and `force`. It writes fields and flags in `struct hfsplus_sb_info`.

## Control Flow
`hfsplus_fill_defaults()` initializes creator/type to `????`, umask/uid/gid from the current task, and part/session to `-1`. `hfsplus_parse_param()` ignores all remount options except `force`, then uses `fs_parse()` and a switch to validate and store each option. Creator/type must be exactly four characters. NLS is loaded once and cannot be changed after set. Negated `decompose` sets `HFSPLUS_SB_NODECOMPOSE`, negated `barrier` sets `HFSPLUS_SB_NOBARRIER`, and `force` sets `HFSPLUS_SB_FORCE`. `hfsplus_show_options()` emits non-default or always-visible options to `/proc/mounts` style output.

## Dependencies
Depends on fs_context/fs_parser, NLS loading, seq_file output, kernel credential/id conversion, and HFS+ mount flags declared in `hfsplus_fs.h`.

## Integration Points
`super.c` installs `hfsplus_parse_param()` in `hfsplus_context_ops`, calls `hfsplus_fill_defaults()` for new mount contexts, and later consumes parsed fields during mount, partition lookup, Unicode conversion, write-barrier decisions, and remount safety checks. `unicode.c` consumes `HFSPLUS_SB_NODECOMPOSE`; fsync/sync paths consume `HFSPLUS_SB_NOBARRIER`; mount/reconfigure consumes `HFSPLUS_SB_FORCE`.

## Risks
Remount intentionally ignores most option changes, which avoids unsafe live charset/identity changes but can surprise callers. The `nls` option loads a module/table and failure aborts parsing. The `creator` and `type` values are copied as raw four-byte fields, so user-visible string escaping in show-options is important. Force can allow risky writes to otherwise protected volumes.

## Test/Build Signals
Build signals include parser-spec compatibility with the kernel fs_context API. Runtime signals include successful mounts with default options, rejection of invalid creator/type lengths, correct `/proc/mounts` option rendering, `nobarrier` suppressing flushes, `nodecompose` changing Unicode behavior, and `force` affecting journaled/locked volume handling in mount and remount paths.
