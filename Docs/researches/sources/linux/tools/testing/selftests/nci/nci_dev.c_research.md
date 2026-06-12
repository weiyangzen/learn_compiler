# Research: sources/linux/tools/testing/selftests/nci/nci_dev.c

## Purpose
This kselftest validates the Linux NFC/NCI stack against a virtual NCI device. It opens `/dev/virtual_nci`, drives NFC generic-netlink commands, emulates controller responses on a helper thread, and verifies device initialization, polling, Type 4 Tag reads, and deinitialization for NCI 1.0 and NCI 2.0 variants.

## Important APIs/Data Structures
Important structures include `struct msgtemplate`, the `FIXTURE(NCI)` state, and NCI command/response byte arrays such as `nci_reset_cmd`, `nci_init_rsp_v2`, and `nci_rf_activate_ntf`. The test uses generic netlink (`NETLINK_GENERIC`, `NFC_GENL_NAME`, `NFC_CMD_*`), NFC raw sockets (`AF_NFC`, `NFC_SOCKPROTO_RAW`), pthreads, and an `IOCTL_GET_NCIDEV_IDX` ioctl on `/dev/virtual_nci`.

## Control Flow
Fixture setup creates a netlink socket, resolves the NFC family and multicast group, opens the virtual device, checks it is powered off, starts a virtual-device thread, and sends `NFC_CMD_DEV_UP`. Tests then query init state, start/stop polling, inject tag activation, exchange APDU-like T4T commands, disconnect the tag, and bring the device down. Teardown sends reset/deinit traffic if the fixture still owns an open device.

## Dependencies
The test depends on kernel NFC generic-netlink support, a loaded virtual NCI driver exposing `/dev/virtual_nci`, NFC UAPI headers, pthreads, and the kselftest harness.

## Integration Points
It is built by the local NCI Makefile and reports through `TEST_HARNESS_MAIN`. It integrates userspace netlink control with virtual device reads/writes to validate kernel NCI state transitions.

## Risks
The code is timing/order sensitive because helper threads block on exact byte sequences. Netlink attribute parsing is minimal and assumes expected kernel response layout. Test runs require privileges and the virtual NCI device; otherwise setup fails early.

## Test/Build Signals
Build requires pthread linkage. Pass signals are kselftest `ASSERT`/`EXPECT` success for both fixture variants. Failures commonly show as mismatched NCI frames, missing device node, netlink family lookup failure, or unexpected powered state.
