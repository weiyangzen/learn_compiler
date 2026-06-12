# Research: sources/linux/drivers/net/can/ctucanfd/ctucanfd_base.c

## Purpose
`ctucanfd_base.c` implements the bus-independent CTU CAN FD SocketCAN driver. It handles register access, endian detection, bit timing, secondary sample point setup, controller modes, TX buffer management, RX FIFO/NAPI, error interrupts, netdevice lifecycle, runtime PM hooks, and common probing.

## Important APIs/data structures
- Exports `ctucan_probe_common()`, `ctucan_suspend()`, and `ctucan_resume()`.
- Uses `struct ctucan_priv` for CAN state, MMIO callbacks, TX ring state, NAPI, clock, and per-device flags.
- Defines nominal and data phase `struct can_bittiming_const` limits.
- Internal TXT buffer enums model hardware states and commands.
- Netdev ops are `ctucan_open()`, `ctucan_close()`, and `ctucan_start_xmit()`.

## Control flow
Common probe allocates a CAN netdevice with echo slots equal to TXT buffers, sets timing/mode callbacks, detects register endianness through the device ID, resets the controller, adds NAPI, and registers the CAN device. Open runtime-PM resumes the device, resets, calls `open_candev()`, requests IRQ, starts the chip, enables NAPI, and starts the queue. TX writes the next TXT buffer and marks it ready under `tx_lock`; TX completion processes finished buffers in FIFO order, echoes or frees SKBs, rotates hardware priorities, and wakes the queue. RX interrupts mask RBNEI and schedule NAPI; NAPI drains RX frames and re-enables RBNEI. Error interrupts synthesize CAN error frames and update CAN state/statistics.

## Dependencies
- Depends on generated register and frame headers for offsets and bit masks.
- Uses SocketCAN helpers for SKB allocation, echo handling, `open_candev()`, `register_candev()`, and `can_bus_off()`.
- Uses runtime PM, clk, NAPI, netdev, and MMIO APIs.

## Integration points
- PCI and platform wrappers call `ctucan_probe_common()` with MMIO base, IRQ, TXT buffer count, clock rate policy, PM policy, and a driver-data callback.
- Netlink configuration reaches `ctucan_set_bittiming()` and `ctucan_set_data_bittiming()` through `struct can_priv`.
- `ctucan_suspend()`/`ctucan_resume()` are wired into PCI and platform PM ops.

## Risks
- TX priority rotation assumes FIFO-like TXT buffer completion; unexpected hardware order can trigger warnings or leave interrupts uncleared.
- RX first-word buffering is subtle: failure to preserve it on SKB allocation failure would desynchronize FIFO reads.
- Interrupt loop cap is very high but still has a stuck-interrupt shutdown path that disables all interrupts.
- Data payload writes/read cast CAN data to `__le32`; alignment and length assumptions must match CAN SKB layout.
- Common probe sets runtime PM and driver data before all failure paths, so cleanup ordering is important.

## Test/build signals
- Build with `CONFIG_CAN_CTUCANFD` must produce the common module and exported symbols.
- Runtime signals include CTU device ID detection in either endian mode, successful reset, `register_candev()` success, NAPI RX delivery, echo TX completion, and error-state transitions under bus fault tests.
