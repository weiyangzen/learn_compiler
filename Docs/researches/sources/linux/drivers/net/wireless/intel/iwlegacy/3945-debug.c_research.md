# Research: sources/linux/drivers/net/wireless/intel/iwlegacy/3945-debug.c

## Purpose
`3945-debug.c` implements debugfs read callbacks for Intel 3945 microcode statistics in the iwlegacy driver. It formats current, accumulated, delta, and max-delta RX, TX, and general statistics for user-space reads.

## Important APIs/Data Structures
The file defines `il3945_stats_flag()`, `il3945_ucode_rx_stats_read()`, `il3945_ucode_tx_stats_read()`, `il3945_ucode_general_stats_read()`, and the exported callback table `const struct il_debugfs_ops il3945_debugfs_ops`. It reads `struct il_priv`, `struct iwl39_stats_rx_phy`, `struct iwl39_stats_rx_non_phy`, `struct iwl39_stats_tx`, `struct iwl39_stats_general`, `struct stats_dbg`, and `struct iwl39_stats_div` fields.

## Control Flow
Each read callback first checks `il_is_alive()` and returns `-EAGAIN` if firmware/device state is not usable. It allocates a zeroed temporary text buffer sized for the formatted section, gathers pointers to current/accumulated/delta/max statistic groups under `il->_3945`, writes a flag summary and tabular counters using `scnprintf()`, copies the result to user space with `simple_read_from_buffer()`, frees the buffer, and returns the read result. The debugfs ops table wires the three callbacks into the common iwlegacy debugfs layer.

## Dependencies
This file depends on `common.h` and `3945.h` for `struct il_priv`, statistics layouts, `il_is_alive()`, `IL_ERR`, and `struct il_debugfs_ops`. It also depends on kernel allocation, endian conversion, seq-style string formatting, and debugfs file private data setup outside this file.

## Integration Points
The common iwlegacy debugfs setup consumes `il3945_debugfs_ops` to create stats files. Firmware notification handling elsewhere updates `il->_3945.stats`, `accum_stats`, `delta_stats`, and `max_delta`; these callbacks only render the latest cached values. User space integrates through debugfs reads.

## Risks
The buffer sizes are manually estimated from structure sizes and fixed constants; adding formatted fields without revisiting `bufsz` could truncate output, though `scnprintf()` bounds writes. Reads are snapshots without explicit locking in this file, so concurrent stats updates may produce mixed current/delta values. The output relies on little-endian conversion only for current firmware-provided stats, while accumulated/delta fields are already host-endian.

## Test/Build Signals
Build signals include successful iwlegacy 3945 compilation with debugfs support. Runtime signals include debugfs stats files returning data while the device is alive, `-EAGAIN` while down, no allocation failures under normal conditions, coherent RX/TX/general tables, and no warnings from buffer overrun or user-copy paths.
