# Research: sources/linux/tools/perf/trace/beauty/sockaddr.c

## Purpose
Formats augmented socket address arguments for perf trace.

## Important APIs/Data Structures
Uses generated `socket_families` strarray and family-specific printers for `AF_LOCAL`, `AF_INET`, and `AF_INET6` socket address structures.

## Control Flow
If augmented syscall data is present, it reads the captured sockaddr from `arg->augmented.args->value`, prints the family, and dispatches to family-specific printers for path, port, IPv4/IPv6 address, flowinfo, and scope id. Without augmentation it prints the pointer value.

## Dependencies
Depends on socket headers, `arpa/inet.h`, Unix socket structures, generated family tables, and perf's augmented syscall argument capture.

## Integration Points
Integrated with perf trace augmented syscalls for bind/connect/accept-like paths where pointer contents are copied for display.

## Risks
The formatter trusts the augmented data shape and has limited family coverage; unsupported families show only the family. Unix paths may not be NUL-terminated in all kernel cases.

## Test/Build Signals
Runtime signal is structured sockaddr output such as `{ .family: PF_INET, port: ..., addr: ... }`; fallback pointer output shows augmentation was unavailable.
