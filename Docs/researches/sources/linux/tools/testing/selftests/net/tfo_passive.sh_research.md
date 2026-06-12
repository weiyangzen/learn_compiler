# Research: sources/linux/tools/testing/selftests/net/tfo_passive.sh

## Purpose

`tfo_passive.sh` verifies that a socket accepted after passive TCP Fast Open has a valid incoming NAPI ID. It uses two `netdevsim` devices linked together, separate server/client namespaces, and the `tfo` helper program to send TFO data and read `SO_INCOMING_NAPI_ID` on the accepted socket.

## Important APIs/Data Structures

- Randomized `NSIM_SV_ID` and `NSIM_CL_ID` choose server and client `netdevsim` device IDs.
- Sysfs paths under `/sys/bus/netdevsim` are used for `new_device`, `del_device`, `link_device`, and `unlink_device`.
- `setup_ns` creates namespaces `nssv` and `nscl`, moves generated netdevsim interfaces into them, assigns IPv4 addresses, brings links up, and enables passive TFO with `net.ipv4.tcp_fastopen=519`.
- Namespace file descriptors and interface indexes are encoded as `fd:ifindex` pairs for the netdevsim link sysfs API.
- `wait_local_port_listen` from `lib.sh` waits until the server helper is listening.

## Control Flow

The script loads `netdevsim`, creates two netdevsim devices, waits for udev, and moves their interfaces into server and client namespaces. It opens namespace file descriptors, reads each interface index, and links the two simulated devices through sysfs. It then starts `./tfo` in server mode under a timeout, waits for the server port, runs `./tfo` in client mode with `MSG_FASTOPEN`, waits for server completion, and reads the output file. A result of `0` is treated as invalid. The script unlinks and deletes devices, cleans namespaces, unloads `netdevsim`, and exits.

## Dependencies

The script sources `lib.sh` and requires root privileges, the `netdevsim` kernel module, sysfs access to the netdevsim bus, `ip`, `udevadm`, `timeout`, `sysctl`, namespace support, and a built `./tfo` helper in the current directory.

## Integration Points

It integrates several kernel subsystems: netdevsim device creation/linking, network namespaces, TCP Fast Open, NAPI ID plumbing, and sysctl configuration. It is meant to run as part of the net selftests after the helper binary has been compiled.

## Risks

Cleanup is not protected by a global trap, so early failures can leave namespaces, netdevsim devices, or a loaded module behind. Random IDs reduce collision risk but do not eliminate it. The script assumes sysfs netdevsim link operations and namespace file descriptor encodings are available and stable. If the helper server times out, `timeout` exits nonzero and the final diagnostics report client/server statuses.

## Test/Build Signals

Success requires both helper processes to exit `0` and the server output file to contain a nonzero NAPI ID. Failures print messages for link setup, invalid NAPI ID, or helper exit statuses. The script has no internal build step, but it depends on `tfo.c` being compiled to `./tfo`.
