# Research: sources/linux/arch/m68k/include/asm/macints.h

## Purpose
Defines the Mac68k interrupt numbering scheme by grouping sources into VIA, PSC, NuBus, and Baboon ranges.

## Important APIs/Data Structures
- Publishes source-base constants like `VIA1_SOURCE_BASE`, `PSC4_SOURCE_BASE`, and `BABOON_SOURCE_BASE`.
- Defines `NUM_MAC_SOURCES`, decoding helpers `IRQ_SRC()` and `IRQ_IDX()`, and named IRQ constants for ADB, VBL, SCSI, SCC, MACE, NuBus slots, and Baboon lines.

## Control Flow
- Interrupt code uses the base/index arithmetic to route cascaded Macintosh interrupt sources from controller-local bits into Linux IRQ numbers.

## Dependencies
- Includes `asm/irq.h`, inheriting the m68k global IRQ-space contract.

## Integration Points
- Works with Mac VIA/PSC/OSS/Baboon interrupt handlers and with Mac-specific drivers that request named IRQs.

## Risks
- The numbering assumes a fixed eight-slot grouping per source block; controller code must preserve that mapping exactly.
- Baboon and NuBus interrupts are cascaded, so any off-by-one error can misroute multiple downstream sources.

## Test/Build Signals
- Build signal is successful Mac68k IRQ handler registration and driver compilation.
- Runtime validation includes correct dispatch of VBL, ADB, SCSI, SCC, NuBus, and media-bay interrupts.
