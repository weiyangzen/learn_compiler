# Research: sources/linux/drivers/gpib/gpio/gpib_bitbang.c

## Purpose
This file implements a GPIO bit-banged GPIB master, intended mainly for Raspberry Pi style GPIO mappings and optional SN75160/SN75161 bus transceivers. It implements GPIB handshakes in software using GPIO descriptors and line interrupts.

## Important APIs/Data Structures
The registered interface is named from `KBUILD_MODNAME` and provides read, write, command, controller control, line status, address, EOS, serial poll stubs, and T1 delay callbacks. `struct bb_priv` is the main private state: IRQs, handshake modes, EOS configuration, buffers/counters, read/write busy flags, phase/debug counters, spinlock, software talker/listener state machines, and direction state. Global GPIO descriptor macros map data lines, control lines, SN7516x controls, and activity LED.

## Control Flow
Attach chooses a pin map (`elektronomikon`, `gpib4pi-1.1`, or `yoga`), optionally disables SN7516x pins, allocates GPIO descriptors through lookup tables, initializes known inactive bus states, sets level shifter controls, initializes the private lock, and requests DAV/NRFD/NDAC/SRQ IRQs with interrupts initially disabled. Read sets receive direction, enables DAV interrupt, asserts NRFD readiness, and waits until DAV interrupt logic fills the caller buffer, sees EOI/EOS, reaches requested length, or times out. Write sets transmit direction, checks for listener presence through NRFD/NDAC, enables NRFD and NDAC interrupts, and waits until the interrupt-driven source handshake sends all bytes.

Command writes are normal writes with ATN already asserted, followed by simple talker/listener state updates based on UNT, UNL, MTA, and MLA command bytes. Status callbacks read GPIO levels and software state. Detach disables/free IRQs, disables YOGA level shifters, releases GPIO descriptors, prints debug counters, and frees private data.

## Dependencies
The file depends on `gpibP.h`, `gpib_state_machines.h`, GPIO consumer and machine lookup APIs, Linux IRQ APIs, delays, scheduling, module parameters, and common GPIB registration.

## Integration Points
The common layer calls this driver's callbacks after interface selection. GPIO lookup tables are tied to the `board->gpib_dev` device name created by the common module. SRQ IRQ updates common board status and wakes common waits/autospoll.

## Risks
The file documents functional limitations: RPi focus, incomplete non-master/device support, no parallel poll, no return-to-local, and no device mode. Several debug lines are duplicated. EOS logic appears inverted in naming: `priv->eos_check` is set from `(priv->eos_flags & REOS) == 0`, and `check_for_eos` returns early when that flag is true, so careful testing is needed. The software handshake is timing-sensitive and depends on GPIO IRQ ordering and line polarity.

## Test/Build Signals
Build should resolve GPIO lookup, descriptor, IRQ, and common GPIB APIs. Runtime tests need real GPIO wiring: attach for each pin map, read/write handshakes against a listener/talker, timeout behavior with missing devices, SRQ interrupt wakeups, T1 delay selection, EOS/EOI termination, and detach/re-attach without stale GPIO or IRQ ownership.
