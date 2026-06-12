# Research: sources/linux/drivers/net/wireless/ath/carl9170/hw.h

## Purpose

`hw.h` is the shared CARL9170 hardware register map and low-level constant contract. It names UART, timer, MAC, random-number, GPIO, memory-controller, EEPROM, interrupt, power, USB, PTA bridge, CAM, SRAM/PRAM, endpoint, FIFO, TX queue, stream, and bitfield helper definitions used throughout the driver.

## Important APIs and data structures

- Register base constants: `AR9170_UART_REG_BASE`, `AR9170_TIMER_REG_BASE`, `AR9170_MAC_REG_BASE`, `AR9170_RAND_REG_BASE`, `AR9170_GPIO_REG_BASE`, `AR9170_MC_REG_BASE`, `AR9170_INT_REG_BASE`, `AR9170_PWR_REG_BASE`, `AR9170_USB_REG_BASE`, and `AR9170_PTA_REG_BASE`.
- MAC register groups cover interrupts, TSF, beacon timers, MAC/BSSID, rates, sniffer/encryption, frame filters, RX/TX counters, CAM/key cache, QoS, AMPDU, DMA, and beacon memory.
- USB register groups cover endpoint mapping, FIFO configuration, DMA control/status, upload aggregation, wakeup, and controller state.
- `enum cpu_clock`, `enum ar9170_usb_ep`, `enum ar9170_usb_fifo`, and `enum ar9170_tx_queues` define hardware modes and queue identities.
- `struct ar9170_stream` defines the optional USB stream framing header.
- `SET_VAL`, `SET_CONSTVAL`, `MOD_VAL`, and `GET_VAL` are shared bitfield helpers for register fields with `_S` shift macros.

## Control flow

This header has no executable flow. Runtime control flow appears in users that write or read these registers through firmware commands or USB register accessors. `mac.c` programs MAC/QoS/beacon/CAM registers, `phy.c` programs PHY/power registers from `phy.h` and `hw.h`, `led.c` programs GPIO registers, `main.c` reads random-number and EEPROM registers, and `debug.c` exposes register snapshots.

## Dependencies

- Uses kernel `BIT()` and fixed-width integer types.
- Assumes register addresses and bit layouts match AR9170 silicon and firmware expectations.
- The stream tags and endpoint sizes must match USB firmware transport behavior.

## Integration points

- `fw.c` validates firmware SRAM/PRAM addresses against `AR9170_SRAM_OFFSET`, `AR9170_SRAM_SIZE`, `AR9170_PRAM_OFFSET`, and `AR9170_PRAM_SIZE`.
- `fwcmd.h` and USB transport code use endpoint and stream constants.
- `debug.h` turns selected register macros into debugfs stat groups.
- `mac.c`, `main.c`, `phy.c`, and `led.c` include this header directly or indirectly for all register programming.

## Risks

- Register-map errors are high-impact and hard to detect at compile time; a wrong address can wedge hardware.
- Bitfield helpers require masks with matching `_S` shift definitions. Missing or wrong shift macros silently produce bad register values.
- Several comments mark undocumented or uncertain hardware behavior. Those values should be treated as hardware-tuned constants rather than obvious refactor targets.
- Queue and endpoint constants are shared with firmware transport assumptions; mismatches can corrupt TX/RX flow.

## Test and build signals

- Build failures identify missing register macros after refactors, but most correctness is runtime-only.
- Hardware smoke tests should cover USB open/stop, register reads, MAC initialization, beacon configuration, DMA start/stop, GPIO LED writes, EEPROM read, and random-number register reads.
- Debugfs hardware register snapshots provide a useful runtime sanity check for register groups defined here.
