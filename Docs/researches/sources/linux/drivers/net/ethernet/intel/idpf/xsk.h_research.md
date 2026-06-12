# Research: sources/linux/drivers/net/ethernet/intel/idpf/xsk.h

## Purpose
This header exposes the IDPF AF_XDP support surface implemented by `xsk.c`. It keeps the rest of the driver independent from libeth/XSK implementation details by forward-declaring IDPF queue types and declaring setup, teardown, polling, transmit, pool, and wakeup entry points.

## Important APIs and Data Structures
- `idpf_xsk_setup_queue()` and `idpf_xsk_clear_queue()` attach or detach XSK state for one queue based on `enum virtchnl2_queue_type`.
- `idpf_xsk_init_wakeup()` initializes per-vector wakeup state.
- `idpf_xskfq_init()` and `idpf_xskfq_rel()` create and destroy XSK fill queue resources for split RX buffer queues.
- `idpf_xsksq_clean()` cleans a TX queue that carries XSK/XDP descriptors.
- `idpf_xskrq_poll()` is the XSK receive poll entry point.
- `idpf_xsk_xmit()` transmits pending XSK frames on an XDP socket TX queue.
- `idpf_xsk_pool_setup()` and `idpf_xsk_wakeup()` are the netdev-facing setup and wakeup operations.
- The header forward declares `struct idpf_buf_queue`, `struct idpf_q_vector`, `struct idpf_rx_queue`, `struct idpf_tx_queue`, `struct idpf_vport`, `struct net_device`, and `struct netdev_bpf`.

## Control Flow
The header itself has no executable control flow. Its declarations define the boundary used by queue lifecycle code, NAPI polling, netdev BPF hooks, and XSK wakeup handling to enter the implementation in `xsk.c`.

## Dependencies
The header depends only on `linux/types.h` for fixed-width integer and boolean types plus forward declarations for IDPF and netdev objects. It deliberately avoids including the full queue, vport, or libeth headers.

## Integration Points
Any IDPF compilation unit that needs AF_XDP behavior includes this header rather than reaching into `xsk.c`. The queue type parameter couples it to Virtchnl2 queue classification, while `netdev_bpf` and `net_device` couple it to the kernel XDP socket control plane.

## Risks
- The header exposes concrete queue pointer types without ownership semantics; callers must know whether the queue is initialized, XDP-enabled, and bound to an XSK pool.
- The `idpf_xsksq_clean()` parameter is named `xdpq` in the declaration but implemented as `xdpsq`; this is harmless but can obscure that the queue may hold both XSK and XDP frames.
- Because most types are forward-declared, signature drift in the implementation will be caught only at compile time when both sides are built.

## Test and Build Signals
Successful compilation confirms declaration/definition agreement with `xsk.c` and callers. Functional signals come from XSK pool setup, NAPI polling, TX wakeup, and queue teardown paths that include this header.
