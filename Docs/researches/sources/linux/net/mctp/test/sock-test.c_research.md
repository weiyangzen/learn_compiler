# Research: sources/linux/net/mctp/test/sock-test.c

## Purpose
`sock-test.c` provides KUnit coverage for PF_MCTP socket behavior, especially extended hardware addressing and bind conflict semantics.

## Important APIs/Data Structures
- KUnit suite name: `mctp-sock`.
- `mctp_test_sock_local_output_config` records expected direct-address output arguments for a static stub of `mctp_local_output()`.
- `mctp_test_bind_setup` values define combinations of local address, network, type, and optional peer connection for bind conflict tests.
- Parameterized `mctp_bind_pair_tests` lists expected bind conflict outcomes.

## Control Flow
- Common setup creates a synthetic MCTP device with hardware address, local EID 8, direct route to EID 9, and a kernel MCTP datagram socket.
- Extended-address send test enables `addr_ext`, uses a static stub for `mctp_local_output()`, sends with `sockaddr_mctp_ext`, and verifies `mctp_dst` device/hardware address fields.
- Extended-address receive test queues an skb with control-block hardware address data and verifies `mctp_recvmsg()` fills `sockaddr_mctp_ext`.
- Bind tests create socket pairs in both orders and assert duplicate/conflict or coexistence based on bind address/net/type/peer rules.
- Invalid bind test verifies bind/connect network mismatch fails.

## Dependencies
- Includes KUnit, static stubs, Linux socket/spinlock APIs, and `utils.h`.
- Textually included by `af_mctp.c` under `CONFIG_MCTP_TEST`, allowing tests to call static socket functions.

## Integration Points
- Exercises `mctp_sendmsg()`, `mctp_recvmsg()`, `mctp_bind()`, `mctp_connect()`, and bind hashing logic in `af_mctp.c`.
- Uses route/device test utilities and the KUnit static-stub framework.

## Risks
- Tests rely on `mctp_default_net(&init_net) == 1`.
- Directly stubbing `mctp_local_output()` requires the static-stub hook in `route.c`/send path to remain compatible.
- Bind conflict expectations are tightly coupled to wildcard and peer matching semantics.

## Test/Build Signals
- Passing `mctp-sock` suite signals extended addressing and bind rules match the documented behavior in these tests.
- Build requires `CONFIG_MCTP_TEST=y` and KUnit support.
