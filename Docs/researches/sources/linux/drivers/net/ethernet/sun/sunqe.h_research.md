# Research: sources/linux/drivers/net/ethernet/sun/sunqe.h

## Purpose
This header defines the hardware register map, bit fields, descriptor formats, ring layout, coherent buffer layout, and private state structures for the Sun QuadEthernet QEC/MACE driver.

## Important APIs/Data Structures
Key structures are `struct qe_rxd`, `struct qe_txd`, `struct qe_init_block`, `struct sunqec`, `struct sunqe_buffers`, and `struct sunqe`. `struct sunqec` represents the shared QEC controller and holds global registers plus four child channel pointers. `struct sunqe` represents one MACE channel, with per-channel registers, MACE registers, descriptor block, coherent packet buffers, ring indices, lock, parent pointer, netdevice pointer, and channel number.

The header defines QEC global register offsets (`GLOB_*`), per-channel QEC registers (`CREG_*`), AMD MACE register offsets and bit fields (`MREGS_*`), descriptor ownership/length bits, fixed ring sizes, ring index macros, `TX_BUFFS_AVAIL`, and offset helpers `qib_offset` and `qebuf_offset`.

## Control Flow
The constants encode how `sunqe.c` drives the hardware. The QEC global controller is configured for MACE mode and local-memory partition sizes. Each channel uses `CREG_RXDS` and `CREG_TXDS` to point at descriptor arrays in `struct qe_init_block`, `CREG_CTRL_TWAKEUP` to start TX, and per-channel status masks for RX/TX/error dispatch. MACE address and logical filter programming uses the internal-address-change bits before writing `MREGS_ETHADDR` or `MREGS_FILTER`.

## Dependencies
This header depends on Linux fixed-width integer types and platform-device/netdevice types included by the C file. It is specific to SBUS/QEC/MACE hardware and assumes coherent memory is available for descriptors and fixed packet buffers.

## Integration Points
`sunqe.c` consumes every structure and macro here for QEC setup, per-channel initialization, RX/TX ring management, multicast hashing, link reads, interrupt decoding, and cleanup. The structures form the netdevice private data and parent-controller state.

## Risks
Ring helper macros use the maximum ring mask while active ring sizes are smaller, so code must index fixed buffer arrays with `entry & (RING_SIZE - 1)` where appropriate. Register bit names overlap TX, RX, QEC, and MACE error domains, so using a mask against the wrong register would mis-handle interrupts. Fixed `PKT_BUF_SZ` and `RXD_PKT_SZ` constrain supported frame sizes.

## Test/Build Signals
Build validation comes from compiling `sunqe.c`. Runtime signals include successful QEC reset, channel reset, descriptor pointer programming, correct RX/TX ring wrap, MACE filter changes, and error-bit decoding through `CREG_STAT_ERRORS`.
