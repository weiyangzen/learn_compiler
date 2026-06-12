# Research: sources/linux/tools/testing/selftests/net/ppp/pppoe.sh

## Purpose

`pppoe.sh` validates PPP over Ethernet. It builds a veth pair between server and client namespaces, starts `pppoe-server`, connects with `pppd` using the PPPoE plugin, and reuses shared PPP connectivity checks.

## Important APIs/Data Structures

- `VETH_SERVER` and `VETH_CLIENT` name the veth endpoints.
- `PPPOE_LOG` captures syslog messages received through a temporary `/dev/log` listener.
- `PPPOE_PLUGIN` is discovered by searching `/usr/{lib,lib64,lib32}/pppd/`.
- `cleanup()` removes namespaces, kills the syslog `socat`, and deletes the log.

## Control Flow

The script sources `ppp_common.sh`, installs cleanup, checks for `pppoe-server`, initializes common PPP requirements and namespaces, and loads the `pppoe` module. It locates `pppoe.so`; absence is reported as a skipped test. It creates a veth pair, moves endpoints into the namespaces, brings them up, starts a `socat` UNIX datagram receiver for `/dev/log`, starts `pppoe-server` with explicit local/remote PPP addresses and plugin path, and starts the client `pppd` with `plugin pppoe.so nic-<veth>`. Shared connectivity checks then validate the session.

## Dependencies

Dependencies include root privileges, `pppd`, `pppoe-server`, `socat`, `iperf3`, the `pppoe` kernel module, the PPPoE `pppd` plugin, `iproute2`, and shared kselftest shell helpers.

## Integration Points

The test exercises kernel PPPoE socket/session handling and the userspace `pppoe-server` plus `pppd` plugin stack. It integrates with `pppoe-server-options` through the `-O` option and uses common PPP namespace/address validation from `ppp_common.sh`.

## Risks

Distribution-specific plugin locations can cause skips. Older `pppoe-server` versions may ignore the `-g` plugin path and use a hardcoded location. The temporary `/dev/log` receiver is useful for failures but depends on syslog message format parsing.

## Test/Build Signals

Success is logged as `PPPoE` with zero `EXIT_STATUS`. If the test fails, the script parses and emits captured PPPoE syslog lines. Missing plugin discovery produces a kselftest skip result.
