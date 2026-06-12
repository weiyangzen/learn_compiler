# Research: sources/linux/drivers/net/ethernet/amd/atarilance.c

## Purpose

This file implements the Atari VME/internal LANCE Ethernet driver for Riebl and PAM cards. It performs legacy address probing, board-type detection, interrupt-vector setup, shared-memory descriptor layout, LANCE initialization, TX/RX handling, interrupt processing, multicast/promiscuous configuration, MAC address storage for Riebl cards, timeout recovery, and module registration.

## Important APIs/Data Structures

- `struct lance_rx_head`, `struct lance_tx_head`, `struct ringdesc`, `struct lance_init_block`, and `struct lance_memory` define the LANCE shared-memory layout.
- `struct lance_ioreg` maps card I/O registers, including data/address ports, interrupt vector, EEPROM, and memory-switch access.
- `enum lance_type` distinguishes old Riebl, new Riebl, and PAM cards, which differ in address source, interrupt setup, memory behavior, and CSR3 configuration.
- `struct lance_private` stores card type, I/O and memory bases, ring indexes, copy function, TX-full bit, and a spinlock.
- `lance_addr_list` enumerates possible memory/I/O address pairs and a slow-copy flag for problematic hardware.
- `addr_accessible()` is a low-level m68k bus-error guarded probe helper.
- `lance_netdev_ops` exports open, close, transmit, multicast, MAC set, TX timeout, and MAC validation callbacks.

## Control Flow

- Module initialization calls `atarilance_probe()`, which only runs on Atari machines and tries each candidate in `lance_addr_list` until `lance_probe1()` succeeds, then registers the netdev.
- `lance_probe1()` tests memory and I/O accessibility/writability, verifies CSR0 behavior, determines card type from EEPROM access or Riebl magic, requests either autovector IRQ 5 or a VME interrupt, reads or assigns the MAC address, initializes the LANCE init block and ring pointers, writes the interrupt vector, sets netdev ops and watchdog timeout, and returns success.
- `lance_open()` initializes rings, programs CSR3 endian/ALE behavior, points CSR1/CSR2 at the init block, starts initialization, waits for IDON, starts the chip, enables interrupts, and starts the queue.
- `lance_start_xmit()` pads short packets, applies the PAM even-length workaround, stops the queue while preparing a descriptor, copies data through the selected copy function, hands the descriptor to the chip, triggers TDMD, and restarts or marks the queue full depending on next descriptor ownership.
- `lance_interrupt()` acknowledges CSR0 events, handles RX and TX completions, updates error/collision stats, restarts the chip on FIFO or memory errors, and wakes the queue when space returns.
- `lance_rx()` consumes host-owned RX descriptors, validates packet boundary and error flags, copies packets from card memory to skbs, submits them with `netif_rx()`, and returns descriptors to hardware.
- `lance_set_mac_address()` allows old/new Riebl cards to update the in-memory init-block MAC and persistent Riebl reserved area while the device is down.

## Dependencies

- Linux netdevice, etherdevice, skbuff, interrupt, module, bitops, and legacy module-parameter APIs.
- Atari m68k platform headers for machine detection, IRQs, VME interrupt allocation, MFP delay, I/O access, and bus-error probing.
- The LANCE hardware programming model and board-specific Riebl/PAM memory conventions.

## Integration Points

- Unlike bus-model drivers, this file does manual legacy probing and keeps a single global `atarilance_dev`.
- The netdev data path integrates through `lance_netdev_ops`.
- Interrupt integration differs by board: PAM/ST Riebl use `IRQ_AUTO_5`, while VME Riebl cards use a dynamically registered VME interrupt vector written into board memory.
- The Riebl reserved area stores the MAC address and magic, and must be avoided by packet buffers.

## Risks

- This snapshot contains an apparent duplicated bare text line inside `lance_rx()` after a comment, which would be a compile-time syntax error.
- The driver performs raw probing of fixed physical addresses and temporarily modifies memory/I/O contents; bus-error handling and restoration are critical.
- `set_multicast_list()` returns when `netif_running(dev)` is true, which appears inverted relative to the comment and other drivers; it may skip live multicast updates.
- Packet buffers must avoid the Riebl reserved range; incorrect offset calculations could overwrite configuration or interrupt-vector storage.
- STOP resets endian mode, so recovery and multicast paths must reprogram CSR3 `BSWP` before normal operation.
- Some probe failure paths after IRQ allocation can return failure without freeing previously acquired IRQ resources.

## Test/Build Signals

- Build signal: Atari/m68k compilation should catch snapshot syntax problems and validate inline assembly constraints in `addr_accessible()`.
- Probe signal: successful initialization prints card type, I/O/memory addresses, IRQ, optional slow-copy marker, and MAC address.
- Runtime signal: CSR0 debug output, RX/TX stats, collision counters, timeout logs, and Riebl default-address warnings indicate exercised paths.
- Hardware signal: PAM odd-length TX padding, Riebl reserved-area preservation, and VME interrupt delivery are board-specific behaviors to validate.
