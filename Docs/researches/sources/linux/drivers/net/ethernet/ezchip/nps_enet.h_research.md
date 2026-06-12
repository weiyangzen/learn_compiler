# Research: sources/linux/drivers/net/ethernet/ezchip/nps_enet.h

## Purpose
`nps_enet.h` defines the register offsets, bit masks, default values, private state, and big-endian MMIO accessors used by the EZchip NPS management Ethernet driver.

## Important APIs/Data Structures
- Register offsets cover TX/RX control and FIFOs, buffer interrupt enable, GE MAC configuration registers, reset, and phase FIFO control.
- Bit masks and shifts describe TX count/error/complete, RX count/CRC/error/complete, interrupt enables, MAC address bytes, filtering, flow control, maximum length, reset, and FIFO initialization fields.
- `struct nps_enet_priv` holds `regs_base`, `irq`, `tx_skb`, `napi`, and cached `ge_mac_cfg_2_value` and `ge_mac_cfg_3_value`.
- `nps_enet_reg_set()` and `nps_enet_reg_get()` wrap `iowrite32be()` and `ioread32be()`.

## Control Flow
There is no independent runtime control flow. The C file uses these constants to compose control register values during reset, open, RX/TX handling, interrupt masking, MAC address programming, and RX mode changes.

## Dependencies
- Linux I/O accessors are expected by the inline register helpers.
- The definitions assume big-endian register layout and word-oriented FIFOs.
- Values in this header are coupled to the hardware programming sequences in `nps_enet.c`.

## Integration Points
- Included only by `nps_enet.c` in this subset.
- Kconfig describes the matching hardware as non-DMA, which is reflected by FIFO register definitions instead of descriptor rings.
- Cached configuration fields in `struct nps_enet_priv` let RX mode and MAC address updates preserve unrelated bits.

## Risks
- Incorrect masks or shifts directly corrupt hardware programming because the C file builds registers manually.
- Big-endian accessors are hardcoded; using this header for a differently ordered integration would fail.
- Maximum frame length constants must stay consistent with RX length masks and netdev MTU handling.
- The private structure contains only one `tx_skb`, matching the one-frame TX model.

## Test/Build Signals
- Compile coverage is achieved by building `nps_enet.c`.
- Runtime register tests should validate MAC address bytes, RX/TX enable bits, interrupt enable bits, and FIFO reset behavior.
- Sparse or compiler warnings around unaligned FIFO copies in `nps_enet.c` can indicate misuse of the word-oriented helpers.
