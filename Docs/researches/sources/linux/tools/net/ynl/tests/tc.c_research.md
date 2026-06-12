# Research: sources/linux/tools/net/ynl/tests/tc.c

## Purpose

`tc.c` exercises generated YNL bindings for traffic-control qdisc and filter operations in an isolated network namespace.

## Important APIs and Data Structures

The fixture stores a tc socket and loopback ifindex. Helpers print qdisc/filter structures, add/delete `clsact`, add/delete a flower filter, and format vlan/gact actions. It uses `tc_newqdisc`, `tc_delqdisc`, `tc_getqdisc_dump`, `tc_newtfilter`, `tc_deltfilter`, `tc_gettfilter_dump`, generated nested setters, indexed action arrays, and Linux TC constants.

## Control Flow

Setup calls `unshare(CLONE_NEWNET)`, selects loopback ifindex 1, and opens `ynl_tc_family`. The `qdisc` test creates an `fq_codel` root qdisc, dumps qdiscs, verifies fq_codel options/statistics, then deletes it. The `flower` test adds `clsact`, installs a flower filter matching VLAN fields with two VLAN actions, dumps filters, verifies key fields, then deletes filter and clsact qdisc.

## Dependencies

The file depends on libynl, `tc-user.h`, kselftest harness, namespace support, TC kernel modules/features, and packet scheduler/action UAPI headers.

## Integration Points

It is built by the tests Makefile as a generated test program and validates complex nested/generated request handling.

## Risks

It requires privilege to unshare and configure TC. Some qdisc/filter/action support may be unavailable, causing skips or failures. Indexed action arrays intentionally leave index 0 unused to match TC action ordering.

## Test and Build Signals

Good signals are successful namespace creation, qdisc add/dump/delete, found fq_codel, clsact support, flower add/dump/delete, and expected VLAN key values.
