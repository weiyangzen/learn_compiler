# Research: sources/linux/drivers/net/can/ctucanfd/ctucanfd.h

## Purpose
`ctucanfd.h` is the shared private interface for CTU CAN FD base, PCI, and platform drivers. It defines driver-private state and declares common probe and power-management helpers.

## Important APIs/data structures
- `struct ctucan_priv` embeds `struct can_priv` first and stores MMIO base, endian-aware register callbacks, TX buffer ring indices/priorities, NAPI state, device/clock pointers, IRQ flags, runtime flags, buffered RX first word, and PCI peer list linkage.
- Declares `ctucan_probe_common()`, `ctucan_suspend()`, and `ctucan_resume()`.
- Uses `enum ctu_can_fd_can_registers` from the generated register-map header through forward declaration.

## Control flow
The header does not implement logic. Bus wrappers allocate resources and pass them into `ctucan_probe_common()`, which initializes `struct ctucan_priv` and registers the CAN netdevice. Runtime paths in `ctucanfd_base.c` use the fields defined here for TX/RX/IRQ and PM flow.

## Dependencies
- Includes `linux/netdevice.h`, `linux/can/dev.h`, and `linux/list.h`.
- Depends on generated register enum definitions from `ctucanfd_kregs.h` in implementation files.

## Integration points
- PCI uses `peers_on_pdev` to track multiple CAN cores behind one PCI device.
- Platform and PCI wrappers provide the `set_drvdata_fnc` callback to attach netdevices to their physical devices.
- `read_reg` and `write_reg` abstract little- vs big-endian register access.

## Risks
- `struct can_priv` must remain the first member for SocketCAN casting.
- TX ring state and hardware TXT buffer state are shared between start-xmit and interrupt paths, protected by `tx_lock`.
- `rxfrm_first_word` buffering is required for RX FIFO reads when SKB allocation fails.

## Test/build signals
- Compile-time signal is successful inclusion by base, PCI, and platform CTU files.
- Runtime validation comes from successful common probe, endian signature detection, NAPI polling, and TX buffer queue operation.
