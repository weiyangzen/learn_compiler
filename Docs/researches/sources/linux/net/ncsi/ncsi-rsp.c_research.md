# Research: sources/linux/net/ncsi/ncsi-rsp.c

## Purpose

This file receives NC-SI response packets, matches them to outstanding requests, validates headers/status/checksums, updates package/channel state, handles OEM and statistics responses, forwards AEN packets, and completes request lifecycle including netlink-driven replies.

## Important APIs and Data Structures

The public packet entry point is `ncsi_rcv_rsp()`. Local dispatch uses `struct ncsi_rsp_handler`, mapping response type to expected payload size and handler. OEM response dispatch uses `struct ncsi_rsp_oem_handler`. Important local helpers include `decode_bcd_u8()` and `ncsi_validate_rsp_pkt()`.

Handlers update `struct ncsi_package`, `struct ncsi_channel`, `struct ncsi_channel_version`, capabilities, modes, MAC/VLAN filters, `struct ncsi_channel_stats`, package UUID, and pending MAC address storage in `struct ncsi_dev_priv`.

## Control Flow

`ncsi_rcv_rsp()` finds the NC-SI device for the original netdevice. AEN packets are delegated to `ncsi_aen_handler()`. Other packets are dispatched by response type, matched to `ndp->requests[hdr->id]`, attached as `nr->rsp`, validated, and then passed to the type-specific handler.

Basic response handlers create packages/channels during discovery, mark channel enable/Tx/filter modes, and update link status. Capability and parameter handlers allocate and fill MAC/VLAN filter tables. Version/statistics handlers convert wire endian and BCD fields into internal state. OEM handlers decode manufacturer-specific get-MAC responses. Netlink-driven requests send a generic netlink response after normal handler processing or return errors for validation failure. All completed responses free the request.

## Dependencies

The file depends on packet layouts from `ncsi-pkt.h`, private state from `internal.h`, netlink reply helpers, checksum calculation from `ncsi-cmd.c`, package/channel allocation helpers from management, and AEN handling from `ncsi-aen.c`.

## Integration Points

It is the receive half of `ncsi-cmd.c` and the completion driver for `ncsi-manage.c` state machines. Event-driven request completion decrements pending request counts in `ncsi_free_request()`, which schedules the next management worker step. Raw netlink command results are delivered through `ncsi-netlink.c`.

## Risks

This file parses firmware-controlled packets, so payload length validation must be correct before dereferencing variable-length fields. Several handlers trust counts from capability/parameter responses to size and index filter arrays. A source anomaly is visible in `ncsi_rsp_handler_rc()`: the call to `ncsi_find_package_and_channel()` appears to have a duplicated `NULL, &nc);` line, which is likely a compile-time syntax error unless this source is preprocessed or otherwise patched in the build. Netlink-driven response handling also calls the normal handler first, so raw commands with side effects can mutate internal state.

## Test and Build Signals

Build should compile this file with all response structs and netlink helpers resolved; the duplicated line noted above is a direct build signal to watch. Runtime tests should cover good and bad checksums, nonzero response/reason codes, every fixed-payload handler, variable-length GP/OEM/GMCMA responses, AEN delegation, request ID miss, disabled/timed-out request handling, netlink success/error replies, and memory cleanup after allocation failures in capability parsing.
