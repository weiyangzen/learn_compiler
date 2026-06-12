# Research: sources/linux/net/mctp/test/utils.h

## Purpose
`utils.h` declares shared KUnit helper types and functions for MCTP route and socket tests.

## Important APIs/Data Structures
- `MCTP_DEV_TEST_MTU` sets the synthetic test device MTU to 68.
- `struct mctp_test_dev` stores the synthetic `net_device`, associated `mctp_dev`, optional hardware address fields, and a transmit skb queue.
- `struct mctp_test_route` wraps `struct mctp_route`.
- `struct mctp_test_bind_setup` describes bind/connect parameters for socket tests.
- Function declarations cover test device, route, destination, skb, and bind helpers.

## Control Flow
- The header has no executable flow; it defines the helper contract implemented by `utils.c`.
- The `mctp_test_create_skb_data()` macro wraps the size-aware skb-data constructor.

## Dependencies
- Includes UAPI netdevice definitions, MCTP core/device headers, and KUnit.
- Depends on internal MCTP route and device structures being visible to tests.

## Integration Points
- Included by `route-test.c`, `sock-test.c`, and `utils.c`.
- Supports tests that are textually included by core source files and helper code compiled as a separate object.

## Risks
- Exposing internal structures to tests makes test code sensitive to route/device layout changes.
- The convenience macro uses `sizeof(*d)`, so callers must pass a pointer to the intended payload object.

## Test/Build Signals
- Header validity is checked by compiling all MCTP KUnit test sources.
- No standalone runtime signals.
