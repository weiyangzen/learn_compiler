# Research: sources/linux/tools/perf/trace/beauty/vhost_virtio_ioctl.sh

## Purpose
Generates a C include fragment containing `vhost_virtio_ioctl_cmds and read variants` string tables for perf trace beauty decoders.

## Important APIs/Data Structures
Exposes generated `static const char *...[]` arrays on stdout. The script accepts optional header-directory arguments and otherwise uses perf's checked-in UAPI header paths.

## Control Flow
Validates or defaults its input directory, prints an array prologue, filters perf beauty copy of vhost/virtio ioctl headers with grep using `VHOST_*` ioctl definitions separated where read direction affects command meaning, rewrites matches with sed into array initializers, optionally sorts or excludes aliases, and prints the closing brace.

## Dependencies
Depends on POSIX shell plus grep, sed, sort, xargs where used, and the source headers: perf beauty copy of vhost/virtio ioctl headers.

## Integration Points
Run by perf beauty generation rules; its stdout is included by C formatters through files under `trace/beauty/generated/`.

## Risks
The regexes intentionally match narrow header forms, so cosmetic header changes can drop entries. Generated arrays also assume constants are dense enough or bit-indexable as encoded by the script.

## Test/Build Signals
A useful build signal is that the generated fragment compiles when included by its C formatter. A useful content signal is diffing regenerated output after UAPI header updates.
