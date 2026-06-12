# Research: sources/linux/tools/testing/selftests/bpf/test_xdp_features.sh

## Purpose
`test_xdp_features.sh` is a shell harness for the `xdp_features` executable. It creates a veth pair split across a network namespace, configures IPv4/IPv6 addresses and offload settings, then verifies several XDP return/action modes.

## Important APIs/data structures
The script defines namespace/interface address constants (`NS`, `V0_IP4`, `V1_IP4`, `V0_IP6`, `V1_IP6`) and a `ret` result variable. Functions are `setup()`, `cleanup()`, `wait_for_dut_server()`, and `test_xdp_features()`. Each test starts `./xdp_features` in server/device-under-test mode on `v1`, waits until it listens, then runs a client instance inside the namespace on `v0`.

## Control flow
With `set -e`, the script traps selected signals to cleanup, calls `test_xdp_features()`, and exits with `ret`. The test sequence covers `XDP_PASS`, `XDP_DROP`, `XDP_ABORTED`, `XDP_TX`, `XDP_REDIRECT`, and `XDP_NDO_XMIT`, alternating IPv6 and IPv4-mapped IPv6 addresses. Any client failure exits early; the last case stores its status in `ret` before cleanup.

## Dependencies
It depends on `ip`, `ethtool`, `ss`, kernel network namespaces, veth support, XDP support, and a built `xdp_features` binary in the current directory. It requires sufficient network administration privileges.

## Integration points
The script is invoked by the BPF selftest suite as a functional wrapper around `xdp_features`. It uses host namespace `v1` as the DUT and namespace `${NS}` as peer traffic generator.

## Risks
`wait_for_dut_server()` can loop indefinitely if the server never starts. Cleanup kills all processes named `xdp_features`, not just children from this script. The trap does not include `EXIT`, so some `set -e` exits may bypass cleanup. Interface and namespace setup errors are redirected to `/dev/null`, reducing diagnostics.

## Test/build signals
Success exits 0 after all modes pass. Failures are primarily nonzero `xdp_features` client exits or setup command failures under `set -e`. Cleanup removes `v1`, deletes the namespace, and kills stale `xdp_features` processes.
