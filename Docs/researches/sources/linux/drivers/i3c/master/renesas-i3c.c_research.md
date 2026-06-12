# Research: sources/linux/drivers/i3c/master/renesas-i3c.c

## Purpose
This file implements the Renesas I3C controller master driver for supported Renesas SoCs. It provides I3C master operations, I2C fallback transfers, dynamic address assignment, CCC handling, interrupt-driven FIFO/response processing, and noirq suspend/resume state restoration.

## Important APIs/Data Structures
Register macros describe protocol select, bus control, timing, command/response queues, data FIFO, bus/transfer status, interrupts, and DATBAS device address table slots. `struct renesas_i3c` is the controller state, including I3C master base, internal transfer state, address slot tracking, timing registers, clock/reset handles, register base, and queued transfer state. `struct renesas_i3c_xfer` contains one or more `struct renesas_i3c_cmd` commands with completion and result state. `renesas_i3c_ops` registers the driver's I3C master callbacks.

## Control Flow
Probe maps registers, enables clocks/resets, requests named IRQs, initializes slot tracking and DAT backup storage, then registers the I3C master. Bus init resets hardware, derives I3C/I2C timing registers from clock and bus rates, initializes thresholds/interrupt masks, assigns the controller dynamic address, and publishes master info. I3C transfers build command descriptors, prefill larger writes, wait for response IRQ completion, and use RX/TX IRQs for FIFO movement. I2C transfers switch protocol mode, issue start/repeated-start/stop conditions, and run through start, RX/TX, transfer-end, and stop IRQs.

## Dependencies
The driver depends on Linux clock, reset, platform, OF, IRQ, I2C, I3C master, completion, bitfield, IO, and `../internals.h` FIFO helpers.

## Integration Points
It registers compatible strings `renesas,r9a08g045-i3c` and `renesas,r9a09g047-i3c`. It integrates with the I3C core through attach/reattach/detach, DAA, CCC, I3C transfer, and I2C transfer callbacks. Device slot indexes are stored in per-device master data and mirrored in DATBAS registers.

## Risks
The file explicitly lists IBI, HotJoin, and target support as TODO. The transfer model uses a single current queued transfer and several IRQ sources, so races around timeout/dequeue and IRQ completion are sensitive. Timing derivation can reject slow configurations. DAA assigns all free slots before knowing how many devices will respond, so address bookkeeping must remain consistent with core registration.

## Test/Build Signals
Build coverage requires the Renesas platform driver and I3C/I2C core headers. Runtime signals include successful named IRQ requests, bus timing setup, DAA address registration, CCC support filtering, I2C repeated-start behavior, and suspend/resume restoring REFCKCTL, MSDVAD, DATBAS, and hardware init state.
