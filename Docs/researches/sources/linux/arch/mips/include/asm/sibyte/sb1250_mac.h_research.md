# Research: sources/linux/arch/mips/include/asm/sibyte/sb1250_mac.h

## Purpose
This header defines the Ethernet MAC register-field vocabulary for the SiByte MAC blocks. It covers link-mode configuration, enable/state control, thresholds, framing, VLAN handling, status/interrupt masks, address filters, receive channel mapping, and MDIO bit-level control.

## Important APIs/Data Structures
Important groups include:
- `M_MAC_*` fields for MAC configuration registers, including retry, burst, pause, duplex, speed selection, bypass mode, and BCM1480 timestamp support.
- Enable and TXD control bits.
- Threshold and frame-configuration fields.
- VLAN tag fields.
- Status and interrupt-mask fields.
- Receive exact-match, mask-match, and hash-filter related fields.
- Type-match configuration, address-filter control, receive channel selection, and MDIO line-control definitions.

No structs are defined. The file describes several related 64-bit register layouts using the common SiByte macro conventions.

## Control Flow
The implied runtime sequence for a MAC driver is:
1. Program MAC configuration, speed/duplex, and threshold settings.
2. Configure frame, VLAN, and address-filter behavior.
3. Enable the MAC.
4. Poll or interrupt on status, and use MDIO controls for PHY management.

Compile-time control flow is extensive. Different passes and chip families gate timestamp support, extra address-mask fields, frame/VLAN/status additions, and some receive-offset/filter capabilities.

## Dependencies
The only direct include is `asm/sibyte/sb1250_defs.h`, which provides the bitfield helpers and feature predicates used throughout the file.

## Integration Points
This header is tightly coupled to:
- MAC and DMA register offsets in `sb1250_regs.h` and BCM1480 register additions.
- Descriptor and DMA semantics from `sb1250_dma.h`.
- Board or platform network code that selects PHY management and receive channel mapping.

It defines what values are legal for the registers that the register-map header locates.

## Risks
- The header spans many revisions and chip families, so field availability is uneven.
- Filter and offset fields are easy to misuse because they affect packet parsing and checksum interpretation.
- Some BCM1480-only additions live in the same logical register families as older SB1250 fields, which raises compatibility risks in shared code.
- MAC configuration errors can appear as dropped packets or incorrect protocol offload behavior rather than obvious faults.

## Test/Build Signals
Useful signals are:
- Clean compile of MAC drivers for SB1250 and BCM1480 feature selections.
- Separate exercise of pass-specific fields such as later address-mask or timestamp-related definitions.
- Runtime network bring-up confirming PHY control, packet filtering, and interrupt/status handling align with the programmed fields.
