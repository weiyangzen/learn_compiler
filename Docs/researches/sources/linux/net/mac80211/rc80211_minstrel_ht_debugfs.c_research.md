# Research: sources/linux/net/mac80211/rc80211_minstrel_ht_debugfs.c

## Purpose

`rc80211_minstrel_ht_debugfs.c` exposes per-station minstrel HT/VHT rate-control statistics through debugfs. It provides human-readable and CSV views of supported rates, selected best rates, sample rates, airtime, throughput, probability, retry counts, and historical success/attempt totals.

## Important APIs/Data Structures

- `minstrel_ht_add_sta_debugfs()` creates `rc_stats` and `rc_stats_csv` files for a station.
- `struct minstrel_debugfs_info` owns a generated buffer and length for an open debugfs file.
- `minstrel_ht_stats_open()` builds the formatted text report.
- `minstrel_ht_stats_csv_open()` builds the CSV report.
- `minstrel_stats_read()` and `minstrel_stats_release()` implement common read/free behavior.
- `minstrel_ht_stats_dump()` and `minstrel_ht_stats_csv_dump()` format one supported group at a time.
- `minstrel_ht_is_sample_rate()` checks whether a packed internal rate is currently in any sample bucket.

## Control Flow

When a debugfs stats file is opened, the open handler allocates a 32 KiB buffer, stores it in `file->private_data`, formats all supported groups into the buffer, records the final length, checks the allocation bound with a WARN, and returns `nonseekable_open()`. Reads use `simple_read_from_buffer()`. Release frees the per-open buffer.

The text view prints headers, then CCK first, HT groups before CCK, and remaining groups after CCK. Each supported rate row marks whether it is current best throughput A-D, max probability P, or currently sampled S. It prints mode, guard interval, streams, MCS/legacy name, packed index, airtime, max throughput, average throughput, average probability, retry count, last interval success/attempt, and cumulative success/attempt totals. The CSV view emits equivalent fields plus total ideal/sample packet counts and average A-MPDU length per row.

## Dependencies

The file depends on debugfs and file operations, `rc80211_minstrel_ht.h` structs/macros/extern arrays, `minstrel_ht_get_tp_avg()`, fixed-point helpers, and Linux buffer read helpers. It is compiled only when the parent rate-control debugfs hooks are available through the build configuration.

## Integration Points

The generic rate-control debugfs station hook in `rate.h` calls the minstrel `add_sta_debugfs` callback when the algorithm is selected and a station debugfs directory exists. The reports expose live `struct minstrel_ht_sta` state owned by the rate-control algorithm.

## Risks

Formatting uses repeated `sprintf()` into a fixed 32 KiB allocation and only warns afterward if the buffer is exceeded, so expanded group/rate counts or added columns could overflow unless the buffer logic is updated. The output reads live stats without additional locking, so values are diagnostic snapshots rather than synchronized state. CSV rows currently repeat aggregate totals per rate row, which consumers must interpret accordingly.

## Test/Build Signals

Build signals include changes to minstrel struct fields, group constants, exported arrays, and debugfs file operation APIs. Runtime signals include the post-format WARN if output plus header exceeds 32 KiB. Useful tests include opening both files for stations with CCK, HT, VHT, and sparse supported groups; verifying sample/best markers; checking CSV parseability; and confirming release frees buffers under repeated opens.
