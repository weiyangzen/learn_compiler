# Research: sources/linux/arch/mips/include/asm/sibyte/bcm1480_regs.h

## Purpose
This header is the BCM1480/BCM1280 physical and relative register map. It extends the older SB1250 register namespace with BCM1480-specific bases, offsets, absolute addresses, and physical address windows for on-chip peripherals and memory-mapped subsystems.

## Important APIs/Data Structures
The main API is address composition:
- `A_BCM1480_*` absolute physical addresses.
- `R_BCM1480_*` relative offsets within a block.
- Helper macros such as `A_BCM1480_MC_BASE(ctlid)` and `A_BCM1480_MC_REGISTER(ctlid, reg)`.

Important families include:
- Memory-controller registers and global MC registers.
- L2 cache control and L2-as-RAM address ranges.
- PCI-X and HyperTransport windows.
- Ethernet MAC and DMA additions, including extra MAC instances.
- DUART absolute/channel register helpers.
- Later sections for generic bus, GPIO, SMBus, system control/debug, data mover DMA, node controller, packet manager, H&R block, high-speed ports, and physical address map constants.

There are no runtime data structures; the file is a register namespace.

## Control Flow
Runtime users generally follow a two-stage flow:
1. Select a block base with an `A_BCM1480_*_BASE` macro.
2. Add a block-local `R_BCM1480_*` offset or use a convenience macro to address a specific instance/register.

Compile-time flow matters as well. The file first includes `sb1250_regs.h` to inherit the shared baseline, then layers BCM1480-only or changed symbols on top. A small set of registers, such as MC ODT and ECC status, are feature-gated for PASS2 and later.

## Dependencies
Direct dependencies are:
- `asm/sibyte/sb1250_defs.h` for feature gating and integer helpers.
- `asm/sibyte/sb1250_regs.h` for the inherited SB1250-compatible address set.

This header intentionally relies on the shared naming conventions from those base headers.

## Integration Points
This file integrates with every block-specific field-definition header:
- `bcm1480_mc.h` for MC register contents.
- `sb1250_mac.h`, `sb1250_dma.h`, `sb1250_ldt.h`, `sb1250_genbus.h`, and similar headers for per-register bitfields.
- Common CSR access macros from the SiByte definitions layer.

It also forms the contract for platform code that decides whether it is programming BCM1250-compatible addresses or BCM1480-specific ones. The comments explicitly warn consumers to use the correct chip-family symbol set.

## Risks
- The biggest risk is mixing BCM1250 and BCM1480 symbols in the same code path. The header is designed to coexist with the old namespace, which is useful for compatibility but easy to misuse.
- Many addresses are absolute physical constants; bugs here do not fail softly.
- Some helper macros encode arithmetic over controller, MAC, or DUART instance numbers without bounds checks.
- Revision-gated definitions can silently disappear depending on `SIBYTE_HDR_FEATURES`.
- The file is broad enough that an accidental address collision or wrong subsystem selection would be hard to spot during review.

## Test/Build Signals
Useful signals for this file are:
- Successful compile of platform code that targets both shared SB1250 blocks and BCM1480-only blocks.
- Separate compile coverage for BCM1480 PASS1 and PASS2 feature masks.
- Low-level tests or bring-up logs that show expected register bases for MC, L2, MAC, DUART, and system-control regions.

Because the file is header-only, most failures appear as bad addresses in consumers rather than direct build errors.
