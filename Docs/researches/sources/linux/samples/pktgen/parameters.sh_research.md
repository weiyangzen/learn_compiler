# Research: sources/linux/samples/pktgen/parameters.sh

## Purpose

Shared pktgen command-line parser that exports benchmark configuration variables and ensures pktgen is available.

## Important APIs and Data Structures

Defines `usage()` and processes getopts for interface, packet size, destination IP/MAC/port, thread range, clone count, message count, burst, delay, verbose/debug, IPv6, append mode, and UDP checksum.

## Control Flow

After parsing options, the script sets defaults for packet size, first thread, thread count, and delay; computes `L_THREAD`; requires `DEV`; warns for missing destination values; and loads the `pktgen` module if `/proc/net/pktgen` is absent.

## Dependencies

Depends on functions such as `info`, `warn`, and `err` from `functions.sh`, bash getopts, exported environment variables, procfs pktgen presence, and `modprobe` for auto-loading.

## Integration Points

Sourced by pktgen benchmark scripts before they configure devices and threads; it standardizes environment variable names consumed by later `pg_set` calls.

## Risks

Must be sourced after `functions.sh`; it shifts positional arguments in the caller; auto-loading pktgen requires privilege; missing destination values are warnings because some scripts provide defaults later.

## Test and Build Signals

Runtime signals are correct exported variables for each option, default values when omitted, module auto-load when needed, and error exit when `-i` is missing.
