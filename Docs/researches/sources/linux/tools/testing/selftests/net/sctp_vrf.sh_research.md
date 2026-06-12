# Research: sources/linux/tools/testing/selftests/net/sctp_vrf.sh

## Purpose
`sctp_vrf.sh` validates SCTP behavior with VRFs and the `net.sctp.l3mdev_accept` sysctl. It builds two client namespaces connected to one server namespace through separate VRF domains and checks which SCTP associations should succeed or fail.

## Important APIs and Data Structures
The script defines client/server IPv4 and IPv6 addresses, ports, and namespaces through variables populated by `setup_ns`. Major functions are `setup`, `cleanup`, `start_server`, `stop_server`, `wait_client`, `do_test`, `do_testx`, and `testup`. `AF`, `CLIENT_IP`, and `SERVER_IP` are rebound to run the same test matrix for IPv4 and IPv6.

## Control Flow
`setup` loads SCTP modules, creates namespaces, disables IPv6 DAD, builds veth pairs, creates `vrf-1` and `vrf-2` in the server namespace, assigns duplicated service addresses across VRFs and dummy/veth devices, and installs per-table routes. `testup` toggles `l3mdev_accept` and runs twelve cases covering unbound listeners, listeners bound to veth devices, listeners bound to VRF devices, and simultaneous listeners in both VRFs. The matrix is executed once for IPv4 and once for IPv6.

## Dependencies
It depends on `lib.sh`, root privileges, `ip`, `ss`, `sysctl`, `modprobe`, `timeout`, SCTP modules (`sctp`, `sctp_diag`), VRF support, and the compiled `sctp_hello` helper.

## Integration Points
The script integrates shell namespace setup with the C SCTP helper. It uses `ss` output to wait until the listener is bound to the intended interface and kselftest namespace cleanup helpers to remove all created namespaces.

## Risks
The test is timing-sensitive around listener startup and socket teardown, using short polling loops and `timeout 3`. It assumes `ss` output includes interface names in a searchable form. Duplicated IP addresses across VRFs are intentional; accidental leakage between tables would change pass/fail expectations.

## Test/Build Signals
Each case prints `TEST NN... [PASS]` or `[FAIL]`. The script exits with the first failing command's status through the chained `setup && ...` flow. Successful execution prints both `***v4 Tests Done***` and `***v6 Tests Done***`.
