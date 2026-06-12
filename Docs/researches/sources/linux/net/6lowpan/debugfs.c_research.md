# Research: sources/linux/net/6lowpan/debugfs.c

## Purpose

`debugfs.c` exposes 6LoWPAN runtime diagnostics and writable IPHC context configuration under debugfs. It lets users inspect and modify per-device IPHC context active/compression flags, prefixes, prefix lengths, and IEEE 802.15.4 short addresses.

## Important APIs/Data Structures

- Global debugfs root: `lowpan_debugfs`.
- Context flag files: `lowpan_ctx_flag_active_fops` and `lowpan_ctx_flag_c_fops`.
- Prefix length file: `lowpan_ctx_plen_fops`.
- Prefix file: `lowpan_ctx_pfx_fops`.
- Context summary: `lowpan_context_fops`.
- IEEE 802.15.4 short address file: `lowpan_short_addr_fops`.
- Public hooks: `lowpan_dev_debugfs_init()`, `lowpan_dev_debugfs_exit()`, `lowpan_debugfs_init()`, and `lowpan_debugfs_exit()`.

## Control Flow

Global init creates `/sys/kernel/debug/6lowpan`. Per-device init creates a directory named after the netdevice, then creates `contexts/show` and one subdirectory per IPHC context id. Each context directory contains `active`, `compression`, `prefix`, and `prefix_len` files.

Writes to `active` and `compression` accept only 0 or 1 and directly set or clear context flag bits. Prefix length writes accept values up to 128 and update under `ctx.lock`. Prefix writes copy a bounded string from userspace, parse eight hexadecimal groups, and update the IPv6 prefix under the context-table lock. IEEE 802.15.4 devices also get an `ieee802154/short_addr` read-only file.

## Dependencies

This file depends on debugfs, seq_file helpers, copy-from-user, lowpan IPHC context structures from `net/6lowpan.h`, `lowpan_is_ll()` from `6lowpan_i.h`, RTNL for short-address reads, and spinlocks in `struct lowpan_iphc_ctx_table`.

## Integration Points

`core.c` calls the global and per-device init/exit hooks. `iphc.c` consumes the context table modified here when compressing and decompressing context-based addresses. Device down handling in `core.c` clears the same active flags exposed here.

## Risks

Writable debugfs files can make malformed or unexpected contexts visible to compression paths. Prefix updates and prefix-length updates are individually locked but not transactionally coupled, so readers can observe an old prefix with a new length or the reverse across separate writes. The prefix parser requires eight explicit hex groups and does not accept compressed IPv6 notation. Debugfs failures are not treated as fatal.

## Test/Build Signals

This file builds only with `CONFIG_6LOWPAN_DEBUGFS`. Runtime signals include `/sys/kernel/debug/6lowpan/<dev>/contexts/show`, per-context files, successful 0/1 flag writes, rejection of invalid flag or prefix length values, and IEEE 802.15.4 `short_addr` presence only on that link-layer type.
