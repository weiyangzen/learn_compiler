# Research: sources/linux/drivers/net/dsa/sja1105/sja1105_dynamic_config.c

## Purpose

This file implements the runtime dynamic-configuration interface for NXP SJA1105/SJA1110 DSA switches. It maps selected static configuration tables into switch-family-specific SPI buffers so callers can update FDB, VLAN, MAC, forwarding, policing, AVB, CBS, and related entries without always resetting and re-uploading the whole static configuration.

## Important APIs/Data Structures

- `struct sja1105_dyn_cmd` is the internal command descriptor used by all dynamic table accesses. It carries command bits such as `valid`, `rdwrset`, `errors`, `valident`, `index`, and `search`.
- `enum sja1105_hostcmd` models P/Q/R/S host commands for search, read, write, and invalidation.
- The exported operation arrays `sja1105et_dyn_ops`, `sja1105pqrs_dyn_ops`, and `sja1110_dyn_ops` define per-table packing functions, maximum entry counts, packed buffer sizes, SPI addresses, and supported operation flags.
- `sja1105_dynamic_config_read()` and `sja1105_dynamic_config_write()` are the public dynamic accessors used by the rest of the driver.
- `sja1105et_fdb_hash()` calculates the first-generation FDB bin from VID and MAC address using the configured L2 lookup polynomial.

## Control Flow

- Callers select a block through `enum sja1105_blk_idx`; the function looks up the matching entry in `priv->info->dyn_ops`.
- Reads validate index/search support, pack a read command, optionally pack a search key into the entry buffer, perform a SPI write to trigger the operation, then poll the same dynamic buffer until hardware clears `VALID`.
- Writes validate range and operation support, pack a write or delete command, optionally pack entry data when `keep` is true, issue a SPI write, and poll for command completion and hardware error status.
- `sja1105_dynamic_config_wait_complete()` uses `read_poll_timeout()` around `sja1105_dynamic_config_poll_valid()` with a 10 us sleep and 100 ms timeout.
- The family-specific command and entry packers handle hardware layout differences, including overlapping command/entry fields, gaps between entry and command words, P/Q/R/S `HOSTCMD` translation, SJA1110 invalidation via `TYPE_ENTRY`, and FDB `LOCKEDS` values returned in command space.

## Dependencies

- Includes `sja1105.h`, which provides table block identifiers, static table entry layouts, packing helpers, register-level SPI helpers, constants, and `struct sja1105_private`.
- Relies on static-config packing functions for many entry formats, reusing those layouts where the dynamic hardware view matches the static table entry.
- Uses `sja1105_xfer_buf()` for SPI I/O and `priv->dynamic_config_lock` to serialize the dynamic interface.
- Depends on Linux polling and bit helpers through the included driver headers.

## Integration Points

- `sja1105_main.c` uses dynamic writes for MAC speed, STP state, PVID/drop-untagged changes, bridge forwarding domains, VLAN membership, FDB add/delete/dump, mirroring, CBS, management routes, and flood control.
- `sja1105_ptp.c` uses dynamic AVB parameter writes when changing the PTP clock pin between periodic output and external timestamp input.
- `sja1105_flower.c` and virtual-link helpers indirectly depend on this file through static reloads and dynamic table support for policing or VL-related tables.
- The exported dyn-op arrays are selected per chip in `sja1105_spi.c` through `struct sja1105_info`.

## Risks

- The table layouts are highly chip-specific and sometimes intentionally break the entry/command abstraction; off-by-one offsets or wrong packed sizes can write unrelated hardware fields.
- `SJA1105_MAX_DYN_CMD_SIZE` must remain large enough for all family-specific packed buffers or reads/writes will fail with `-ERANGE`.
- Search support exists only for selected tables; callers using `SJA1105_SEARCH` against unsupported blocks receive `-EOPNOTSUPP`.
- The dynamic interface is serialized by one mutex, but callers must still coordinate with static reloads and in-memory static table updates to avoid stale software state.
- Polling timeouts or hardware error bits are surfaced as errors, so callers need to handle partial software-state changes they may have made before invoking the dynamic write.

## Test/Build Signals

- Build signal: all packing callbacks must match the `struct sja1105_dynamic_table_ops` signatures and every referenced static packing function must be available through the driver headers.
- Runtime signal: bridge FDB, VLAN, STP, mirroring, CBS, management transmit, and MAC link-up paths should complete dynamic reads/writes without `-EOPNOTSUPP`, `-ERANGE`, `-ETIMEDOUT`, or hardware error reports.
- Hardware signal: `sja1105_dynamic_config_wait_complete()` returning success indicates the switch cleared `VALID` and accepted the command.
- Regression signal: repeated FDB dump/add/delete and VLAN add/delete exercise both indexed operations and search/delete paths across first-, second-, and third-generation chip op tables.
