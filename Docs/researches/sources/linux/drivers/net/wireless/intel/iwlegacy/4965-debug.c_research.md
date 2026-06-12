# Research: sources/linux/drivers/net/wireless/intel/iwlegacy/4965-debug.c

## Purpose

`4965-debug.c` provides the Intel 4965-specific debugfs statistics readers for the iwlegacy driver. It converts the latest firmware/uCode statistics snapshots stored in `struct il_priv` into human-readable text for debugfs consumers. The file is diagnostic-only: it does not update hardware state, request fresh firmware statistics, or participate directly in packet handling.

The exported object is `il4965_debugfs_ops`, which supplies RX, TX, and general statistics read callbacks to the common iwlegacy debugfs registration path.

## Important APIs and Data Structures

- `const struct il_debugfs_ops il4965_debugfs_ops`: Intel 4965 debugfs callback table. It binds `.rx_stats_read`, `.tx_stats_read`, and `.general_stats_read` to this file's static reader functions.
- `il4965_ucode_rx_stats_read()`: debugfs read callback for RX statistics. It reports OFDM, CCK, general non-PHY, and HT OFDM counters.
- `il4965_ucode_tx_stats_read()`: debugfs read callback for TX statistics, including regular retry/timeout counters and aggregation counters under `stats_tx.agg`.
- `il4965_ucode_general_stats_read()`: debugfs read callback for general firmware statistics such as temperature, timestamp, sleep/slot counters, debug counters, diversity counters, and RX enable/SOS counters.
- `il4965_stats_flag()`: shared formatter for `il->_4965.stats.flag`, decoding clear-state, operating band, and narrow-band status bits.
- `struct il_priv`: the private driver state passed as `file->private_data`; this file reads only its `_4965` statistics fields.
- `struct il_notif_stats` substructures: `stats_rx_phy`, `stats_rx_non_phy`, `stats_rx_ht_phy`, `stats_tx`, `stats_general_common`, `stats_dbg`, and `stats_div`.
- `_4965.stats`, `_4965.accum_stats`, `_4965.delta_stats`, `_4965.max_delta`: current little-endian firmware counters plus host-maintained accumulated, latest delta, and maximum-delta views.

The static format strings `fmt_value`, `fmt_table`, and `fmt_header` centralize column layout. Current firmware values are converted with `le32_to_cpu()`, while accumulated/delta/max fields are already stored as host-endian `u32` values by the updater in `4965-mac.c`.

## Control Flow

Each debugfs read callback follows the same pattern:

1. Recover `struct il_priv *il` from `file->private_data`.
2. Refuse reads with `-EAGAIN` unless `il_is_alive(il)` reports that firmware is running.
3. Allocate a temporary zeroed text buffer sized from the relevant statistics structure sizes.
4. Select pointers into `il->_4965.stats`, `accum_stats`, `delta_stats`, and `max_delta`.
5. Append the common statistics flag block with `il4965_stats_flag()`.
6. Append rows with `scnprintf()`, preserving bounds by passing `bufsz - pos`.
7. Copy the generated text to userspace with `simple_read_from_buffer()`.
8. Free the temporary buffer and return the read result.

`il4965_ucode_rx_stats_read()` is the longest path. It prints four sections: OFDM PHY counters, CCK PHY counters, general RX counters, and OFDM HT counters. `il4965_ucode_tx_stats_read()` prints basic TX counters followed by aggregation-related counters. `il4965_ucode_general_stats_read()` prints scalar general values and tabular common/debug/diversity counters.

## Dependencies

This file includes only `"common.h"` and `"4965.h"`, relying on those headers for driver types, firmware statistic structures, bit masks, logging helpers, allocation helpers, and debugfs operation definitions.

Kernel APIs used directly include:

- `kzalloc()` and `kfree()` for temporary read buffers.
- `scnprintf()` for bounded string formatting.
- `simple_read_from_buffer()` for debugfs read semantics.
- `le32_to_cpu()` for firmware-provided little-endian values.
- Standard debugfs callback signatures using `struct file`, `char __user *`, `loff_t`, and `ssize_t`.

The data displayed here depends on update work performed elsewhere. In this subset, `4965-mac.c` receives statistics notifications in `il4965_hdl_stats()` and, under `CONFIG_IWLEGACY_DEBUGFS`, updates `accum_stats`, `delta_stats`, and `max_delta` through `il4965_accumulative_stats()`.

## Integration Points

- PCI probe in `4965-mac.c` assigns `il->debugfs_ops = &il4965_debugfs_ops` when `CONFIG_IWLEGACY_DEBUGFS` is enabled.
- Firmware notification handling in `4965-mac.c` keeps `il->_4965.stats` current enough for these debugfs readers.
- The common debugfs layer calls these callbacks when user space reads the corresponding debugfs files.
- The callbacks use `il_is_alive()` as the integration gate so users do not read stale or uninitialized firmware statistics before runtime uCode is active.

## Risks

- Buffer sizing is manually estimated using structure sizes multiplied by constants. `scnprintf()` prevents overflow, but if new rows are added without adjusting `bufsz`, debugfs output can be silently truncated.
- The readers perform no explicit locking around `il->_4965.stats` or derived accumulators. Concurrent firmware notification handling may update values while debugfs output is being formatted, so rows can represent a mixed snapshot.
- Current firmware counters require endian conversion, while accumulative fields do not. Mixing these conventions in future edits can produce incorrect numbers.
- `il4965_accumulative_stats()` in `4965-mac.c` explicitly does not handle counter rollover; these reports expose that limitation through `delta` and `max` columns.
- The text says the displayed statistics are based on the last notification and may not reflect current firmware activity. Consumers should treat the values as diagnostic snapshots, not live hardware reads.

## Test and Build Signals

- Build coverage requires `CONFIG_IWLEGACY`, Intel 4965 support, and `CONFIG_IWLEGACY_DEBUGFS` for the ops table to be wired into runtime debugfs registration.
- Basic runtime signal: after firmware reaches alive state, reading the RX, TX, and general stats debugfs files should return formatted sections instead of `-EAGAIN`.
- Error-path signals: reads should return `-ENOMEM` if temporary buffer allocation fails and should not leak the buffer after `simple_read_from_buffer()`.
- Integration signal: receiving firmware statistics notifications in `4965-mac.c` should change the current, cumulative, delta, and max columns visible through these callbacks.
- No standalone unit tests are present in this file; practical validation is by kernel build, debugfs availability, and manual inspection of output while the device is active.
