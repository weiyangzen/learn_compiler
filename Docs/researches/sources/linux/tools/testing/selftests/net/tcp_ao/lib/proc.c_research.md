# Research: sources/linux/tools/testing/selftests/net/tcp_ao/lib/proc.c

## Purpose

`lib/proc.c` reads and compares per-thread-network-namespace TCP/IP counters from `/proc`. TCP-AO tests use it to assert that kernel netstat/SNMP counters moved in the expected direction after a scenario.

## Important APIs and Data Structures

Public APIs are `netstat_read`, `netstat_free`, `netstat_print_diff`, and `netstat_get`. Internal helpers include `lookup_type`, `lookup_get`, `lookup_get_column`, `netstat_read_type`, `snmp6_read`, and `__netstat_print_diff`.

The main data structures are `struct netstat`, a linked list keyed by header type, and `struct netstat_counter`, storing a counter name and `uint64_t` value. The parser handles `/proc/thread-self/net/netstat`, `/proc/thread-self/net/snmp`, and `/proc/thread-self/net/snmp6`.

## Control Flow

`netstat_read` opens the thread-specific netns proc files, parses paired header/value lines for `netstat` and `snmp`, parses one-counter-per-line `snmp6`, and returns an allocated linked list. `netstat_get` searches all groups for a named counter. `netstat_print_diff` compares two snapshots in order and prints any counter that changed or newly appears. `netstat_free` releases all allocated names, arrays, and list nodes.

## Dependencies

The file depends on `/proc/thread-self/net/*` availability, Linux netstat/SNMP text formats, pthread-aware namespace behavior, `reallocarray`, and logging/error helpers from `aolib.h`.

## Integration Points

TCP-AO tests use this module for counters such as `TCPAOGood`, `TCPAOBad`, `TCPAORequired`, `TCPAOKeyNotFound`, and `TCPAODroppedIcmps`. It complements socket-level TCP-AO counters returned by getsockopt helpers elsewhere in the library.

## Risks

The parser is format-sensitive and assumes counters do not disappear between snapshots. It searches only by counter name, so duplicate names across groups could be ambiguous. Counter snapshots are not atomic with test traffic, so callers must synchronize threads and interpret deltas carefully.

## Test and Build Signals

Build success requires proc parser dependencies and the shared header. Runtime signals are successful opening/parsing of all three proc files, printed diffs for changed counters, and correct `not_found` behavior from `netstat_get`.
