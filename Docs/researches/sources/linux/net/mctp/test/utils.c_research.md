# Research: sources/linux/net/mctp/test/utils.c

## Purpose
`utils.c` implements shared KUnit helpers for MCTP tests: synthetic netdevice creation, route/destination setup, skb construction, and socket bind setup.

## Important APIs/Data Structures
- Device helpers: `mctp_test_create_dev()`, `mctp_test_create_dev_with_addr()`, `mctp_test_create_dev_lladdr()`, and `mctp_test_destroy_dev()`.
- Route helpers: `mctp_test_create_route_direct()`, `mctp_test_create_route_gw()`, `mctp_test_route_destroy()`, and `mctp_test_dst_setup()`.
- Packet helpers: `mctp_test_skb_set_dev()`, `mctp_test_create_skb()`, and `__mctp_test_create_skb_data()`.
- Socket helper: `mctp_test_bind_run()`.

## Control Flow
- Device creation allocates an `ARPHRD_MCTP` netdev, registers it, obtains its `mctp_dev`, sets the net id, opens it, and captures transmitted skbs in a queue through `ndo_start_xmit`.
- Route helpers allocate local test route wrappers, set direct or gateway fields, and insert them into the netns route list.
- Destination setup takes a device reference, sets MTU/output callback/source address, and reads the first local EID under the device address lock.
- Bind helper creates a kernel MCTP socket, optionally connects it, then performs bind and returns the bind errno.

## Dependencies
- Includes netdevice, MCTP, ARP hardware type, MCTP device, packet scheduler, and `utils.h`.
- Depends on live MCTP device registration and route namespace state.
- Uses KUnit assertions in helper code.

## Integration Points
- Used by both `route-test.c` and `sock-test.c`.
- Test output callback uses `dev_direct_xmit()` so transmitted packets are captured by the synthetic netdev TX queue.

## Risks
- Helpers insert routes directly into internal lists; tests must call the destroy helper to keep route refs balanced.
- Device helper assumes `__mctp_dev_get()` succeeds after netdev registration.
- `mctp_test_destroy_dev()` purges queued packets and drops MCTP device refs before unregistering the netdev; misuse can produce refcount imbalance.

## Test/Build Signals
- Compiled as `test/utils.o` under `CONFIG_MCTP_TEST`.
- KUnit assertions inside helpers fail early when synthetic device, route, skb, or socket setup breaks.
