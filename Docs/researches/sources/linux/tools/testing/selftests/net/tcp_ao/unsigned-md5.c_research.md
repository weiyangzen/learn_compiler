# Research: sources/linux/tools/testing/selftests/net/tcp_ao/unsigned-md5.c

## Purpose
This test exercises interoperability and exclusion rules between unsigned TCP, TCP-MD5, and TCP-AO connections. It validates matching and mismatching server/client authentication modes, AO-required behavior, attempts to add AO or MD5 after establishment, and VRF/l3index conflict rules.

## Important APIs/Data Structures
- `try_accept()` configures the server-side listener with optional MD5, optional AO, optional AO-required, then accepts or expects failure and validates counters.
- `try_connect()` configures the client socket with optional MD5/AO and source binding, then connects or expects timeout/key rejection.
- `open_add()`, `try_to_add()`, and `try_to_preadd()` cover pre-establishment and post-establishment attempts to combine AO and MD5 keys.
- `setup_vrfs()` creates `ksft-vrf`, assigns table/index values, and adds a VRF route when `NET_VRF` is available.
- `try_add_key_vrf()` installs AO keys with optional `TCP_AO_KEYF_IFINDEX`.
- `client2` and `client3` are extra source addresses used to distinguish matching and nonmatching key selectors.

## Control Flow
The server first waits for the client to add extra IP addresses, adds routes back to them, and then runs a long ordered matrix: AO server against AO/MD5/unsigned clients, AO-required server cases, MD5 server cases, unsigned server cases, mixed AO+MD5 server cases, dual-key client rejection cases, post-establishment add failures, and VRF conflict cases.

The client mirrors the same port sequence, binding to the source address required for each selector match or mismatch. Expected negative cases register AO or hash trace expectations, then rely on timeout, refused connect, or `EKEYREJECTED`. Positive cases expect a connected socket and cleanup through `test_kill_sk()`.

## Dependencies
The file depends on optional TCP-MD5 and optional VRF kernel support, TCP-AO helpers in `aolib.h`, trace expectation helpers for AO and MD5/hash paths, namespace routing helpers, and the shared paired socket polling/counter utilities.

## Integration Points
This is the TCP-AO suite's main cross-feature compatibility test with legacy TCP-MD5. It integrates AO counters (`TCPAOGood`, `TCPAORequired`, `TCPAOKeyNotFound`) with MD5 counters (`TCPMD5NotFound`, `TCPMD5Unexpected`) and verifies that kernel key lookup restrictions across l3index/VRF selectors match the documented matrix in the source.

## Risks
The test is synchronization-heavy and every client/server case must consume the same port and barrier order. Optional MD5 or VRF support changes the number of executed cases through skips, so result accounting relies on `should_skip_test()` behavior. Negative cases often depend on timeout and namespace counters, which can be noisy if unrelated traffic enters the namespace.

## Test/Build Signals
`main()` declares 73 kselftest result points. Success is indicated by expected connections or expected failures for each matrix row, matching AO/MD5 counter increments, successful optional skips when TCP-MD5 or VRF is unavailable, and expected trace events for key-not-found, AO-required, MD5-required, and MD5-unexpected paths.
