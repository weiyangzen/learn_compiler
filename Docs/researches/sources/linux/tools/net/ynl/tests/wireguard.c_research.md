# Research: sources/linux/tools/net/ynl/tests/wireguard.c

## Purpose

`wireguard.c` is a small YNL-based command-line utility that dumps WireGuard device and peer information for a selected interface.

## Important APIs and Data Structures

Important helpers are `print_allowed_ip()`, `print_peer_header()`, `print_peer()`, and `build_request()`. It uses `ynl_wireguard_family`, `wireguard_get_device_req`, `wireguard_get_device_dump()`, generated request setters for ifindex/ifname, and generated list free helpers.

## Control Flow

`main()` requires one argument, opens a WireGuard YNL socket, allocates a request, converts the argument to an ifindex when possible or treats it as an ifname, dumps device data, prints each interface and peer list, then frees the response, request, and socket.

## Dependencies

The file depends on libynl, `wireguard-user.h`, address conversion APIs, errno handling, and kernel WireGuard generic netlink support.

## Integration Points

The tests Makefile does not list it in the active generated program sets shown here, but the source is a consumer of generated WireGuard user bindings and can be built similarly.

## Risks

There is no kselftest harness or namespace setup. Public keys are printed as hex with a note that production formatting should use constant-time handling. `errno` is not reset before `strtol`, so previous errno state could affect parsing.

## Test and Build Signals

Good signals are successful build/link, correct usage error for missing argument, successful socket creation, non-null dump response, and printed interface/peer/allowed-IP data for an existing WireGuard device.
