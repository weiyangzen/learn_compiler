# Research: sources/linux/arch/mips/include/asm/sibyte/sb1250_dma.h

## Purpose
This header defines the register fields and descriptor formats for SiByte DMA engines. It covers both Ethernet/serial DMA channels and the separate data-mover DMA engine, including configuration registers, descriptor layouts, transfer status, checksum/CRC options, and hardware-assisted copy semantics.

## Important APIs/Data Structures
This file is effectively a descriptor-schema library. Major groups are:
- `M_DMA_*`, `S_DMA_*`, `V_DMA_*`, and `G_DMA_*` fields for Ethernet/serial DMA configuration registers.
- Descriptor-doubleword definitions for DMA descriptors `A` and `B`, including status, address, size, packet, and option fields.
- Ethernet receive/transmit status and option bits.
- Serial receive/transmit option definitions.
- Data-mover specific `DM_DSCRA_*` and `DM_DSCRB_*` fields for source/destination direction, L2 targeting, prefetch, zero-memory, checksum, and CRC behavior.

There are no C structs; the descriptors are described as bit-packed 64-bit words assembled by macros.

## Control Flow
The implied consumer flow is:
1. Program channel configuration registers.
2. Build descriptor rings or chains by composing descriptor words with this header’s macros.
3. Point hardware at descriptor bases and counts.
4. Interpret current-descriptor pointers and status bits as transfers progress.

Compile-time control flow is substantial. Many unaligned descriptor types, extra packet-lost counters, RX/TX pause bits, and checksum/CRC helpers are gated on later SB1250 passes, 112x support, or BCM1480-family builds.

## Dependencies
The only direct include is `asm/sibyte/sb1250_defs.h`, which provides:
- The bitfield helper macros.
- The feature-gating predicates that shape the visible DMA ABI.

## Integration Points
This header integrates with:
- MAC/DMA register addresses from `sb1250_regs.h` and BCM1480 register additions.
- Ethernet MAC configuration from `sb1250_mac.h`.
- Any data-mover or network driver that allocates descriptor rings and interprets completion status.

In practice, it is one half of the DMA contract: the register map tells software where the DMA block is, while this file tells it how to format descriptors and control words.

## Risks
- Descriptor fields are overloaded across hardware generations. Some bits mean different things depending on pass level and DMA mode.
- Ethernet descriptor status reuses option-space bits in later passes, which is easy to misread.
- Unaligned descriptor support and advanced offload bits are heavily revision-gated.
- Because the file is macro-only, there is no type distinction between Ethernet descriptors and data-mover descriptors.

## Test/Build Signals
Strong signals include:
- Successful compilation of consumers for SB1250 pass1, pass2, pass3, and BCM1480 feature selections.
- Driver code using both ring and chain descriptor formats without missing-symbol failures.
- Hardware or emulator tests that validate descriptor programming, packet completion, and data-mover copy/checksum behavior.

Build-only validation is useful here because revision gating directly changes the visible descriptor vocabulary.
