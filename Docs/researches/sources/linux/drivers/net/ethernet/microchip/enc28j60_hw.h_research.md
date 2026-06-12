# Research: sources/linux/drivers/net/ethernet/microchip/enc28j60_hw.h

## Purpose

This header defines the ENC28J60 hardware interface used by `enc28j60.c`: banked register addresses, bit masks, PHY register IDs, SPI opcodes, FIFO memory layout, status-vector field positions, frame size limits, and LED configuration constants.

## Important APIs/Data Structures

- Address masks `ADDR_MASK`, `BANK_MASK`, and `SPRD_MASK` encode the ENC28J60 banked register model and special dummy-read requirement.
- Common registers `EIE`, `EIR`, `ESTAT`, `ECON2`, and `ECON1` are defined along with bank-specific registers for RX/TX pointers, hash filters, pattern match, MAC control, MII management, MAC address, revision, and flow control.
- PHY register constants include `PHCON1`, `PHSTAT1`, `PHHID1`, `PHHID2`, `PHCON2`, `PHSTAT2`, `PHIE`, `PHIR`, and `PHLCON`.
- Bit masks describe interrupt enables/status (`EIE_*`, `EIR_*`), MAC control (`MACON*`), MII command/status (`MICMD_*`, `MISTAT_*`), RX filter control (`ERXFCON_*`), PHY settings/status (`PHCON*`, `PHSTAT*`, `PHIE_*`, `PHIR_*`), and packet control flags (`PKTCTRL_*`).
- TX status-vector macros `TSV_SIZE`, `TSV_BYTEOF()`, `TSV_BITMASK()`, and `TSV_GETBIT()` decode transmit status bits.
- RX status-vector macros `RSV_SIZE`, `RSV_BITMASK()`, and `RSV_GETBIT()` decode receive status bits.
- SPI opcodes include `ENC28J60_READ_CTRL_REG`, `READ_BUF_MEM`, `WRITE_CTRL_REG`, `WRITE_BUF_MEM`, bit-field set/clear, and soft reset.
- FIFO layout constants split internal RAM into `RXSTART_INIT` through `RXEND_INIT` and `TXSTART_INIT` through `TXEND_INIT`.

## Control Flow

The header itself has no executable control flow. Its constants drive the control flow in `enc28j60.c`: register helpers mask addresses and switch banks using the address encoding; hardware initialization writes MAC/PHY/filter constants; IRQ handling checks interrupt and status-vector bits; RX/TX routines use FIFO boundary constants and frame-size limits; and low-level SPI helpers emit the opcode constants defined here.

## Dependencies

The header depends only on normal C preprocessing and is guarded by `_ENC28J60_HW_H`. It is tightly coupled to the ENC28J60 datasheet and to `enc28j60.c`, which expects these numeric definitions to match the chip's register map and internal memory map.

## Integration Points

`enc28j60.c` includes this file directly and uses nearly every category of definitions. Kconfig's write-verify option also relies on register pointer constants from this header. The SPI driver and device tree binding do not consume this header directly, but the compiled driver behavior depends on it.

## Risks

- Incorrect register-bank bits or missing `SPRD_MASK` marking would cause SPI reads to use the wrong command length or target the wrong register.
- FIFO start/end constants partition the ENC28J60 internal memory; changing them without matching RX/TX logic can corrupt packets.
- Status-vector bit positions are used for error handling and retry decisions; wrong bits would misclassify packet failures.
- `MAX_FRAMELEN` is fixed at 1518, so VLAN or larger-frame behavior must be considered carefully in driver changes.

## Test/Build Signals

- Compile success of `enc28j60.c` is the immediate validation signal for this header.
- Runtime signals include correct chip revision read, MAC programming, TX status decoding, RX status decoding, and stable FIFO pointer movement.
- Packet tests should cover normal RX/TX, CRC/length error handling, multicast filtering, late collision handling, and register reads that require dummy cycles.
