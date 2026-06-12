# Research: sources/linux/drivers/s390/cio/blacklist.c

## Purpose
`blacklist.c` implements the s390 `cio_ignore` mechanism. It parses boot-time and procfs commands that add or remove ccw device numbers from an ignore bitmap so Linux does not discover or use selected devices.

## Important APIs/Data Structures
The blacklist bitmap is `bl_dev[ssid][word]`, covering every subchannel number for every SSID. `range_action` selects add or free. Important helpers include `blacklist_range()`, `parse_busid()`, `blacklist_parse_parameters()`, `is_blacklisted()`, and procfs functions for `/proc/cio_ignore`. `struct ccwdev_iter` tracks proc seq-file iteration and range formatting.

## Control Flow
Boot parameter parsing is installed with `__setup("cio_ignore=", blacklist_setup)`. Parameters can name individual devices, ranges, `all`, `ipldev`, `condev`, and inverted entries prefixed by `!`. Parsed ranges set or clear bits across SSID/devno ranges. `is_blacklisted()` tests the bitmap during subchannel validation.

With procfs enabled, `/proc/cio_ignore` supports writes of `free ...`, `add ...`, and `purge`. Freeing devices schedules conditional CSS evaluation for not-online subchannels; purge calls `ccw_purge_blacklisted()`. Reading the proc file iterates the whole bitmap and prints compact single devices or ranges.

## Dependencies
The file depends on s390 CIO constants, IPL metadata for `ipldev`, `console_devno` for `condev`, CSS evaluation, ccw purge support, procfs/seq_file, user-copy helpers, hex parsing, and CIO debug logging.

## Integration Points
`blacklist.h` exposes `is_blacklisted()` to the broader CIO device discovery path. Boot command line and `/proc/cio_ignore` are the userspace/admin interfaces. CSS re-evaluation integrates freed devices back into discovery.

## Risks
Parsing accepts both old-style devno and full `cssid.ssid.devno` forms but only stores SSID/devno in the bitmap; cssid is parsed but not represented in `bl_dev`. Range validation must prevent wraparound across SSIDs. Proc writes are capped at 65536 bytes but still parse mutable buffers in place. Incorrect blacklist state can hide boot-critical devices or expose devices intended to be ignored.

## Test/Build Signals
Build coverage requires CIO/CSS and optional procfs paths. Runtime signals include boot `cio_ignore=` hiding selected devices, `/proc/cio_ignore` showing compact ranges, proc writes adding/freeing/purging devices, freeing a device triggering CSS evaluation, and `is_blacklisted()` returning expected values for single and ranged entries.
