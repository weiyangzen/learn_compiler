# Research: sources/linux/drivers/soc/qcom/cmd-db.c

## Purpose
This driver maps Qualcomm Command DB reserved memory and exposes lookup APIs that translate resource string IDs into hardware addresses, auxiliary data, and slave IDs for RPMh-style shared resources.

## Important APIs/Data Structures
`struct cmd_db_header` describes the reserved-memory database header, including magic, resource headers, checksum, and data. `struct rsc_hdr` describes a slave/resource section, and `struct entry_header` describes each named resource. Exported APIs are `cmd_db_ready()`, `cmd_db_read_addr()`, `cmd_db_read_aux_data()`, `cmd_db_match_resource_addr()`, and `cmd_db_read_slave_id()`.

## Control Flow
The core initcall registers a platform driver for `qcom,cmd-db`. Probe locates the reserved memory for the device node, memremaps it write-combining, verifies the magic bytes, creates a debugfs dump file, and marks PM as not required. Lookup helpers first call `cmd_db_ready()`, then scan resource headers and fixed-width 8-byte IDs for a padded string match.

## Dependencies
The driver depends on OF reserved memory, memremap, platform devices, debugfs/seq_file for optional dumps, endian helpers, and `soc/qcom/cmd-db.h` enum definitions. Kconfig depends on `OF_RESERVED_MEM`.

## Integration Points
RPMh and other Qualcomm platform drivers query this database to discover SoC-specific resource addresses and auxiliary metadata. Debugfs `cmd-db` provides a human-readable dump when debugfs is enabled.

## Risks
There is one global `cmd_db_header`, so only one database instance is supported. Bad magic or missing reserved memory makes all exported lookups fail or defer. IDs are fixed-size padded byte strings, so callers must use exact resource names. Address matching has special VRM handling that intentionally ignores lower offset bits for contiguous VRM resources.

## Test/Build Signals
Build with `CONFIG_QCOM_COMMAND_DB=y/m`. Runtime tests should verify early `cmd_db_ready()` returns `-EPROBE_DEFER`, probe rejects invalid magic, known resource IDs return expected addresses/aux data/slave IDs, and debugfs output lists expected slaves and entries.
