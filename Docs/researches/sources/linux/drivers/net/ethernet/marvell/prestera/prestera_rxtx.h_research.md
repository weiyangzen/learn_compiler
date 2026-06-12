# Research: sources/linux/drivers/net/ethernet/marvell/prestera/prestera_rxtx.h

## Purpose
`prestera_rxtx.h` declares the Prestera RX/TX interface used by the rest of the Prestera driver. It keeps SDMA implementation details private while exposing switch-level lifecycle, port-level setup, and packet transmit entry points.

## Important APIs and Data Structures
- `prestera_rxtx_switch_init(struct prestera_switch *sw)` allocates and initializes the switch RX/TX backend.
- `prestera_rxtx_switch_fini(struct prestera_switch *sw)` tears down that backend.
- `prestera_rxtx_port_init(struct prestera_port *port)` performs per-port transmit-headroom setup.
- `prestera_rxtx_xmit(struct prestera_port *port, struct sk_buff *skb)` transmits an SKB through the Prestera CPU/SDMA path and returns `netdev_tx_t`.
- The header forward-declares `struct prestera_switch` and `struct prestera_port`, and includes `<linux/netdevice.h>` for `netdev_tx_t`.

## Control Flow
The header defines the intended call order: initialize switch RX/TX state before port initialization or transmit, initialize each port before packet egress, call the transmit function from the netdev TX path, and finalize switch RX/TX during switch teardown.

## Dependencies
- Implemented by `prestera_rxtx.c`.
- Consumers need Prestera switch/port definitions from other driver headers.
- The transmit API depends on the Linux networking stack's `struct sk_buff` and `netdev_tx_t`.

## Integration Points
- Prestera switch initialization includes this API to bring up CPU-port packet handling.
- Prestera port/netdev code uses `prestera_rxtx_port_init()` to reserve DSA headroom and `prestera_rxtx_xmit()` as the egress function.
- The implementation integrates with hardware RXTX events, SDMA descriptors, DSA tags, and devlink traps, but those details are intentionally hidden from header users.

## Risks
- No explicit readiness predicate is exposed; callers must obey init/fini ordering externally.
- The header does not document ownership of the SKB on transmit errors, so callers must rely on netdev conventions and implementation behavior.
- Port initialization currently cannot fail in practice, but the return type permits future failure and callers should still check it.

## Test and Build Signals
- Compile users should include this header without pulling in SDMA-private types.
- Link tests should verify all four declarations resolve when Prestera RX/TX support is built.
- Runtime validation should ensure no transmit path calls `prestera_rxtx_xmit()` after `prestera_rxtx_switch_fini()`.
