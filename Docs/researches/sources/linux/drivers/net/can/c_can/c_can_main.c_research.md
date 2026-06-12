# Research: sources/linux/drivers/net/can/c_can/c_can_main.c

## Purpose
This file is the shared Bosch C_CAN/D_CAN SocketCAN core. It handles message-object programming, bit timing, open/close, NAPI interrupt processing, TX/RX data movement, CAN state/error reporting, RAM reset hooks, PM helpers, and exported allocation/registration functions used by bus wrappers.

## Important APIs/data structures
The core operates on `struct c_can_priv` from `c_can.h`. Key constants describe C_CAN control, test, status, bit-timing, interface command, arbitration, and message-control bits. `c_can_bittiming_const` describes supported timing limits.

Externally visible functions include `alloc_c_can_dev()`, `free_c_can_dev()`, `register_c_can_dev()`, `unregister_c_can_dev()`, and, under `CONFIG_PM`, `c_can_power_down()` and `c_can_power_up()`. Netdev callbacks are `c_can_open()`, `c_can_close()`, and `c_can_start_xmit()`.

## Control flow
Bus wrappers allocate and initialize `c_can_priv`, then register through `register_c_can_dev()`. Open runtime-resumes the device, initializes RAM, opens the CAN core, requests the IRQ, starts the chip, enables NAPI and interrupts, and starts the queue. Close reverses the sequence.

Chip start configures automatic retransmission, loopback/listen-only test modes, invalidates and sets up RX message objects, resets last-error-code state, clears TX ring state, programs bit timing, selects active pins, and marks CAN active. TX writes a frame through IF2, places echo skb, and starts or caches transmission depending on ring position. Interrupts disable module IRQs and schedule NAPI. The NAPI poller handles status changes, bus errors, RX message objects, and TX completions, then reenables interrupts unless bus-off.

## Dependencies
The core depends on SocketCAN, netdevice/NAPI, IRQ handling, pinctrl, runtime PM, and bus-provided register callbacks. D_CAN-specific PM and reset behavior depends on wrapper-provided RAMINIT hooks and register maps.

## Integration points
`c_can_platform.c` and `c_can_pci.c` are the primary consumers of exported helpers. `c_can_ethtool.c` supplies ethtool ops used during registration. SocketCAN netlink supplies bit timing, ctrlmode, restart, and berr-counter queries.

## Risks
The hardware message-object model is subtle: C_CAN prioritizes lower TX object numbers rather than acting as a FIFO, while D_CAN supports more linear ring behavior. RX polling intentionally handles gaps to avoid reordering and quota starvation. Interface command busy timeouts and status-register differences between C_CAN and D_CAN are hardware-sensitive. Error-state transitions must avoid duplicate or missed CAN error frames.

## Test/build signals
Build signals include C_CAN core as module and built-in, with and without `CONFIG_PM`. Runtime coverage should include C_CAN and D_CAN variants, 32 and 64 message objects, loopback, listen-only, berr reporting, RX overflow, bus-off and recovery, TX ring wrap/cached transmission, NAPI quota behavior, suspend/resume on D_CAN, and wrapper remove paths.
