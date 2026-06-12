# Research: sources/linux/tools/net/ynl/tests/ovs.c

## Purpose

`ovs.c` tests generated YNL bindings for the Open vSwitch datapath family by creating, reading, dumping, and cleaning up a datapath.

## Important APIs and Data Structures

The fixture stores `struct ynl_sock *ys` and `char *dp_name`. It uses `ynl_ovs_datapath_family`, `ovs_datapath_new_req`, `ovs_datapath_get_req`, `ovs_datapath_get_req_dump`, `ovs_datapath_del_req`, generated setters, generated response/list free helpers, and `ynl_dump_foreach`.

## Control Flow

Setup opens the OVS datapath socket. Teardown deletes the tracked datapath if it was created. The `crud` test creates datapath `ynl-test`, gets it by name, validates the returned name, dumps all datapaths, prints each, and verifies the new datapath appears in the dump.

## Dependencies

The file depends on libynl, `ovs_datapath-user.h`, kselftest harness, and kernel OVS datapath netlink support.

## Integration Points

The tests Makefile maps `CFLAGS_ovs` to the generated `ovs_datapath` flags and builds this as a generated test program.

## Risks

The fixed datapath name can collide with an existing object in a reused environment. Cleanup depends on the socket still working. Kernel OVS support may be absent, causing setup or operation failures rather than skips.

## Test and Build Signals

Success is socket creation, zero return from datapath create, successful get and dump responses, returned name `ynl-test`, and cleanup without leaving the datapath behind.
