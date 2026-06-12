# Research: sources/linux/drivers/net/can/ifi_canfd/ifi_canfd.c

## Purpose
`ifi_canfd.c` is a SocketCAN platform driver for the I/F/I CAN_FD soft IP block. It supports classic CAN and CAN FD, ISO and non-ISO FD modes, loopback, listen-only, bus error reporting, RX/TX FIFO operation, NAPI receive/error handling, and platform-bus probing through an MMIO register interface.

## Important APIs/Data Structures
- Register offset and bit macros define controller command/status, RX/TX FIFO, interrupt mask/status, timing, transmitter delay compensation, error counters, filters, IP ID, and version registers.
- `struct ifi_canfd_priv` embeds `struct can_priv`, NAPI state, the netdev pointer, and mapped MMIO base.
- `ifi_canfd_bittiming_const` supplies broad nominal/data timing limits to SocketCAN.
- `ifi_canfd_netdev_ops` wires open/close/start_xmit; `ifi_canfd_ethtool_ops` exposes timestamp info.
- `ifi_canfd_of_table` binds compatible `ifi,canfd-1.0`.

## Control Flow
Probe maps the MMIO resource, obtains IRQ 0, validates the IP ID against `IFI_CANFD_IP_ID_VALUE`, rejects revisions below `IFI_CANFD_VER_REV_MIN_SUPPORTED`, allocates one-echo-slot CAN netdev, installs NAPI, reads the CAN clock from hardware, sets CAN FD as the default mode, advertises supported control modes, registers the CAN device, and stores the platform drvdata.

Open calls `open_candev()`, requests the shared IRQ, starts the hardware through `ifi_canfd_start()`, enables NAPI, and starts the queue. Close stops the queue, disables NAPI, resets/stops the IP, frees the IRQ, and closes the CAN device.

`ifi_canfd_start()` hard-resets the IP, selects timing format, programs nominal and data timing plus transmitter delay, installs broad receive filters for standard, extended, and CAN FD traffic, resets FIFOs, clears interrupts, builds the STCMD mode word from listen-only/loopback/FD/ISO settings, enables IRQs, unlocks/resets/enables the error counter, and finally enables normal operation. `ifi_canfd_stop()` resets the error counter, hard-resets the IP, masks/clears interrupts, and marks the CAN state stopped.

TX uses the controller TX FIFO. `ifi_canfd_start_xmit()` drops invalid skbs through CAN core helper logic, checks for FIFO full, stops the queue, encodes standard or extended ID with the controller's extended-ID bit swap, encodes DLC/RTR/FD/BRS flags, writes payload words, clears repeat/suspend settings, stores echo skb slot 0, and writes `IFI_CANFD_TXSTCMD_ADD_MSG`. TX completion is handled in the IRQ path by `IFI_CANFD_INTERRUPT_TXFIFO_REMOVE`, which consumes the echo skb, updates stats, and wakes the queue on TX FIFO IRQs.

IRQ handling reads `IFI_CANFD_INTERRUPT`; zero means not ours. It clears pending interrupts except the set-IRQ bit. RX FIFO, state, warning, bus-off, and error-counter sources disable IRQs and schedule NAPI. TX sources wake the queue and, for remove events, complete echo accounting.

NAPI polling first handles state changes, RX FIFO overflow, optional last-error-code style bus errors, and then normal RX frames. `ifi_canfd_read_fifo()` allocates CAN or CAN FD skb, decodes DLC, ID, ESI/BRS/RTR, payload, updates stats, removes the FIFO entry, acknowledges RX interrupts, and submits the skb. Error helpers create CAN error skbs for RX overflow, protocol errors, warning/passive/bus-off transitions, and bus error counters.

## Dependencies
- Linux platform device, MMIO helpers, IRQs, NAPI, netdev, and module platform driver support.
- SocketCAN core APIs: CAN device allocation/registration/open/close, CAN FD DLC conversion, echo skb helpers, CAN error skb allocation, bus-off handling, bit timing callbacks, and `can_berr_counter`.
- Device tree must expose a compatible platform device with MMIO resource and IRQ.

## Integration Points
- Kconfig symbol `CAN_IFI_CANFD` and the local Makefile control whether this file is built.
- OF compatible `ifi,canfd-1.0` binds the platform driver.
- User space configures bitrate, data bitrate, FD/non-ISO FD, listen-only, loopback, and bus error reporting through standard SocketCAN netlink interfaces.
- Hardware filter programming currently installs accept-all filters rather than integrating with per-socket CAN filtering.

## Risks
- Extended ID bit swapping is required on both RX and TX; mistakes corrupt arbitration IDs.
- `ifi_canfd_open()` calls `ifi_canfd_start()` before `napi_enable()`, so interrupt ordering during bring-up should be considered carefully if hardware can interrupt immediately.
- Payload copies use 32-bit accesses into skb data and MMIO FIFO registers; alignment and partial-word behavior depend on kernel/hardware expectations.
- Error counter reset/enable sequencing is register-specific and tied to IRQ acknowledgement.
- The driver supports both ISO and non-ISO FD; STCMD bit construction must match SocketCAN control mode semantics.
- Only one echo slot is allocated, so queue stop/wake behavior must keep TX FIFO use serialized enough for echo accounting.

## Test/Build Signals
- Builds as `ifi_canfd.o` when `CONFIG_CAN_IFI_CANFD` is enabled.
- Probe should fail clearly on wrong IP ID or too-old revision; successful probe logs register base, IRQ, and clock.
- Runtime validation should cover classic CAN and CAN FD TX/RX, standard and extended IDs, BRS/ESI flags, listen-only, loopback, ISO versus non-ISO FD, bus-off recovery, RX FIFO overflow, and bus error reporting.
