# Research: sources/linux/include/dt-bindings/clock/tenstorrent,atlantis-prcm-rcpu.h

## Purpose
Defines clock and reset indices for the Tenstorrent Atlantis PRCM RCPU controller binding. It gives device-tree consumers symbolic IDs for RCPU roots, bus/peripheral clocks, and reset lines.

## Important APIs/Data Structures
The file exports `CLK_*` IDs for PLL/root/divided RCPU clocks and peripheral clocks such as DMA, watchdog, timer, mailbox, security, UART, SPI, I2C, QSPI, GPIO, CAN, and I2S. It also exports `RST_*` IDs for reset controls over corresponding blocks.

## Control Flow
No code executes. Device tree nodes include this header and use `CLK_*` or `RST_*` constants in clock or reset specifiers; the PRCM provider receives the numeric index and maps it to the hardware resource.

## Dependencies
No includes. It depends on the Atlantis PRCM clock/reset provider using the same ordinal layout.

## Integration Points
Integrates Atlantis platform DTS files with Linux common clock and reset-controller consumers. The combined clock/reset header keeps the two ID spaces near the binding that owns both controls.

## Risks
Clock IDs and reset IDs share generic names but are separate namespaces, so specifier context matters. Renumbering any ID breaks DTB/provider compatibility. Generic prefixes like `CLK_` can collide if included carelessly outside DTS-oriented contexts.

## Test/Build Signals
Build signals are DTS preprocessing success. Runtime signals include clock/reset provider lookup success and peripheral probe failures if a clock or reset specifier references a missing index.
