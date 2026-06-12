# Research: sources/linux/drivers/net/ethernet/i825xx/ether1.c

## Purpose
This file implements the Acorn Ether1 network driver for ARM/Acorn expansion cards using the Intel 82586. It manages paged on-card RAM, constructs 82586 command and receive areas, handles interrupts, transmits and receives packets, probes expansion cards, and registers the netdev.

## Important APIs and Data Structures
The driver uses hardware structure typedefs from `ether1.h` such as `scb_t`, `iscp_t`, `scp_t`, `cfg_t`, `sa_t`, `mc_t`, `tdr_t`, `nop_t`, `tx_t`, `tbd_t`, `rfd_t`, and `rbd_t`. `struct ether1_priv` stores mapped base address, TX/RX ring offsets, bus type, and reset/restart state. Netdev operations are `ether1_open`, `ether1_close`, `ether1_sendpacket`, `ether1_setmulticastlist`, and `ether1_timeout`.

## Control Flow
Probe requests expansion-card resources, maps IOC fast space, resets the card, reads the MAC from IDPROM, RAM-tests on-card memory, installs netdev operations, and registers the device. Open requests IRQ and calls `ether1_init_for_open`, which writes SCP/ISCP/SCB/config/address/multicast/TDR/NOP blocks into card RAM, builds circular RX RFD/RBD/buffer chains, initializes TX ring pointers, releases reset, and waits for command completion. TX allocates card RAM for TX command, TBD, packet data, and trailing NOP, writes them to card RAM, rewires the previous NOP link, and stops the queue if a full-size frame no longer fits. Interrupts acknowledge SCB status, process TX completions, restart CU when needed, process received frames, and resume RX on not-ready status.

## Dependencies
The driver depends on Acorn expansion-card APIs, ARM I/O accessors, legacy netdevice APIs, SKB helpers, and inline ARM assembly for optimized card-RAM transfers.

## Integration Points
Kconfig selects this driver with `CONFIG_ARM_ETHER1`; the Makefile builds `ether1.o`. It binds to Acorn expansion-card IDs `MANU_ACORN` and `PROD_ACORN_ETHER1`.

## Risks
On-card RAM paging and interrupt masking are fragile; buffer copies must preserve page register state. Multicast programming is stubbed, so RX mode changes are not implemented. TX/RX ring integrity is maintained by offsets in card memory, and corruption leads to restart or packet loss. The watchdog timeout is very short at `5 * HZ / 100`.

## Test/Build Signals
Build signals require ARM Acorn headers and expansion-card support. Runtime signals include successful RAM tests, initialization command completion, TDR messages only on real link issues, RX/TX packet counters, and no buffer chaining errors in logs.
