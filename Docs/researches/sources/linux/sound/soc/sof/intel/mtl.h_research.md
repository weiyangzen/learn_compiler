# Research: sources/linux/sound/soc/sof/intel/mtl.h

## Purpose
This header defines Meteor Lake and later ACE-family register offsets and bit masks for DSP subsystem power, SoundWire/IPC interrupts, mailbox windows, ROM status, primary-core power, and firmware state codes.

## Important APIs and Data Structures
- Power registers include `MTL_HFDSSCS`, `MTL_HFPWRCTL`, `MTL_HFPWRSTS`, and PTL variants.
- IPC registers include `MTL_DSP_REG_HFIPCXTDR`, `HFIPCXTDA`, `HFIPCXIDR`, `HFIPCXIDA`, `HFIPCXCTL`, and data payload registers.
- Interrupt fields include `MTL_HFINTIPPTR`, `MTL_DSP_IRQSTS`, host IPC masks, and SoundWire masks.
- SRAM/mailbox macros define `MTL_SRAM_WINDOW_OFFSET()`, uplink/downlink offsets, and sizes.
- ROM/FSR constants define detailed ACE firmware boot states and IMR validity status.

## Control Flow
The header has no executable control flow. Its constants drive register polling, IPC programming, firmware boot state checks, and debug dumps in `mtl.c` and later platform files.

## Dependencies
Consumers need Linux bit macros such as `BIT()` and `GENMASK()`. The header itself is included by MTL, LNL, and NVL platform implementation files.

## Integration Points
`mtl.c` uses nearly all of these definitions for power, boot, interrupt, and IPC paths. `lnl.c` and `nvl.c` reuse MTL IPC and D0i3 offsets in their chip descriptors. PCI platform descriptors indirectly select behavior that depends on these masks through `hw_ip_version`.

## Risks
Wrong register offsets or masks would break firmware boot, IPC communication, SoundWire interrupt handling, or power transitions. State-code constants are diagnostic as well as functional for ROM polling; incorrect values can cause false boot timeouts.

## Test and Build Signals
Build coverage confirms macro availability. Runtime signals include successful MTL/ARL/LNL/NVL firmware boot, IPC interrupts, SoundWire IRQs, and debug logs reporting expected ROM state/error values.
