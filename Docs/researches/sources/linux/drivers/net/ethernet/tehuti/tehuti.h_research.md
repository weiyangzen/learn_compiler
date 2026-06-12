# Research: sources/linux/drivers/net/ethernet/tehuti/tehuti.h

## Purpose

This header defines the private interface and hardware layout for the legacy Tehuti 10G driver. It contains compile-time feature switches, driver identity strings, FIFO and descriptor structures, per-device private state, hardware-statistics structures, register offsets, interrupt bits, descriptor bitfield helpers, and debug macros used by `tehuti.c`.

## Important APIs/Data Structures

- `struct pci_nic` represents a board-level PCI device with shared MMIO registers, selected interrupt mode, port count, and per-port private contexts.
- `struct bdx_priv` is the main per-port/netdev state. It stores MMIO base, NAPI object, Rx/Tx FIFOs, Rx/Tx descriptor databases, Tx lock, port identity, message level, hardware stats, PCI/netdev pointers, FIFO sizing, and interrupt coalescing register values.
- FIFO wrappers (`struct fifo`, `txf_fifo`, `txd_fifo`, `rxf_fifo`, `rxd_fifo`) hold DMA/virtual addresses, hardware register offsets, cached read/write pointers, memory size, size mask, packet size, and receive-buffer source IDs.
- Rx structures (`struct rx_map`, `struct rxdb`, `struct rxf_desc`, `struct rxd_desc`) map SKBs/DMA addresses to hardware descriptors and decode receive completion metadata such as buffer count, RX FIFO queue, errors, packet ID, and VLAN tags.
- Tx structures (`union bdx_dma_addr`, `struct tx_map`, `struct txdb`, `struct pbl`, `struct txd_desc`) describe circular Tx bookkeeping and the physical buffer list consumed by hardware.
- `struct bdx_stats` mirrors hardware L2 counter layout for ethtool statistics.
- Macros such as `READ_REG`, `WRITE_REG`, `TXD_W1_VAL`, `INT_REG_VAL`, `GET_INT_COAL`, and register/interrupt constants encode the device register ABI.

## Control Flow

- `tehuti.c` includes this header, allocates `struct bdx_priv`, initializes FIFO register fields using the register constants, and calls `READ_REG`/`WRITE_REG` for all MMIO access.
- Probe and open paths size FIFOs using `FIFO_SIZE`, `FIFO_EXTRA_SPACE`, and per-FIFO size fields; Tx/Rx paths then advance cached FIFO pointers and write hardware WPTR registers.
- Rx completion processing reads `struct rxd_desc`, extracts fields with `GET_RXD_*` macros, finds the original SKB through `rxdb`, and posts replacement `struct rxf_desc` entries.
- Tx maps SKB data/fragments into `struct pbl` entries, emits `struct txd_desc`, and stores corresponding DMA/SKB release records in `struct txdb`.
- Interrupt paths use `IR_*`, `IR_RUN`, `IR_EXTRA`, and `IR_ALL` constants to mask, acknowledge, and classify device interrupt causes.

## Dependencies

- Kernel headers for modules, PCI, netdevice, Ethernet helpers, DMA mapping, ethtool, VLAN, firmware, MII, IP/TCP checksum support, interrupts, delays, vmalloc, and user access.
- `tehuti.c` depends on every register and descriptor definition here matching the hardware layout.
- Endianness helpers select no-op or swapped CPU/chip conversions based on `__BIG_ENDIAN`.

## Integration Points

- Netdev feature integration is represented by constants such as `BDX_MAX_MTU`, `BDX_NDEV_TXQ_LEN`, checksum/TSO compile switches, and VLAN descriptor fields.
- Ethtool integration uses `BDX_DRV_NAME`, `BDX_DRV_VERSION`, `struct bdx_stats`, FIFO sizing macros, and coalescing macros.
- PCI integration uses `PCI_DEV_CTRL_REG`, `PCI_LINK_STATUS_REG`, and helpers to inspect maximum payload, read request size, and link lanes.
- Firmware and hardware reset/start paths use version registers, clock PLL constants, init semaphore/status registers, and MAC/GMAC control registers.

## Risks

- This header encodes raw hardware offsets and descriptor formats. Any mismatch with silicon or firmware expectations causes silent packet corruption or device hangs.
- The 32-bit/64-bit address helper macros depend on `BITS_PER_LONG`; nonstandard architecture assumptions would break descriptor address emission.
- `BDX_LLTX` changes the locking model by bypassing the normal netdev transmit lock and relying on `priv->tx_lock`.
- Register naming is legacy and terse; confusing similarly named TXD/TXF/RXD/RXF offsets can make ring programming incorrect.
- Several macros perform bit shifts without the stronger type checking used in newer `FIELD_PREP` helpers.

## Test/Build Signals

- Build signal: `tehuti.c` must compile with this header and the selected compile-time switches.
- Static signal: descriptor and stats structure sizes must match the assumptions in ethtool count checks and FIFO descriptor-size calculations.
- Runtime signal: successful open confirms that register constants, FIFO sizes, interrupt masks, and descriptor layouts are coherent enough for firmware load and ring startup.
- Diagnostic signal: private register reads, ethtool stats, and link/status logs help validate that offsets map to the expected hardware blocks.
