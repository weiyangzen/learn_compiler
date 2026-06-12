# Research: sources/linux/tools/testing/selftests/bpf/netcnt_common.h

## Purpose

`netcnt_common.h` defines shared counter storage layouts and sizing constants for BPF network-counting selftests. It gives C and BPF code common structures for packet/byte counters and per-CPU padded storage.

## Important APIs and Data Structures

The file defines `MAX_PERCPU_PACKETS`, `SIZEOF_BPF_LOCAL_STORAGE_ELEM`, `BPF_LOCAL_STORAGE_MAX_VALUE_SIZE`, and `PCPU_MIN_UNIT_SIZE`. `union percpu_net_cnt` contains packet, byte, previous timestamp, and previous counter fields overlaid with a `PCPU_MIN_UNIT_SIZE` byte array. `union net_cnt` contains packet and byte counters overlaid with a maximum local-storage-sized byte array.

## Control Flow

There is no runtime control flow; this is a pure header. Its behavior is compile-time layout and size selection for tests that include it.

## Dependencies

It depends only on `<linux/types.h>` for fixed-width kernel-style integer types. The sizing constants are derived from expected kernel local-storage limits and per-CPU allocation assumptions.

## Integration Points

The unions are intended for BPF programs and user-space test code that must agree on counter value layout. The padded `data` members force allocation sizes that exercise large local-storage and per-CPU map behavior.

## Risks

The size estimates intentionally approximate kernel internal structures. If kernel local-storage metadata grows beyond the reserved estimate, tests using the maximum value size may become invalid. Architecture differences are partly covered by generous padding but remain a source of boundary sensitivity.

## Test and Build Signals

Build success confirms the shared layouts compile for both user-space and BPF-facing includes. Runtime signals come from dependent network counter tests successfully creating maps/storage with these value sizes and observing consistent packet and byte counters.
