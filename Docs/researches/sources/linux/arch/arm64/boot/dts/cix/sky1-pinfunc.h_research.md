# Research: sources/linux/arch/arm64/boot/dts/cix/sky1-pinfunc.h

## Purpose
This header is the pin multiplexing constant catalog for the Cix Sky1 platform. It gives DTS authors symbolic encodings for pad selection and alternate functions across multiple pad banks so pinctrl nodes can be expressed symbolically rather than with raw bitfields.

## Important APIs/Data Structures
The main API is the large family of `CIX_PAD_*_FUNC_*` macros. Each macro encodes a pad index in the high bits and a function selector in the low bits using the pattern `(pad << 8 | func)`. The header covers several functional regions: plain GPIOs, SFI I2C/I3C/SPI pads, QSPI, display, audio/HDA/I2S, UARTs, clocks, CSI clocks, Ethernet GMAC0/1, PM GPIOs, and more. The macro namespace is the data structure; it effectively describes the legal pinmux matrix exposed by Sky1.

## Control Flow
The file contributes at preprocessing time only. DTS pinctrl groups include one or more of these macros in vendor-specific properties, dtc resolves them into integers, and the Sky1 pinctrl driver later decodes those integers to program mux registers for the chosen pads and functions.

## Dependencies
It depends on Cix DTS files, the Sky1 pinctrl binding/property format, and a driver that interprets the packed `(pad << 8 | func)` encoding consistently. Because the header is broad, it also indirectly depends on stable pad numbering across hardware documentation and RTL revisions.

## Integration Points
The header integrates deeply with board DTS authoring. The local Cix board manifests compile DTBs that likely include this file, and the generated constants bridge descriptive board wiring to the vendor pinctrl driver. It also acts as shared vocabulary across multiple peripheral classes, so many otherwise unrelated DTS fragments meet here.

## Risks
This kind of packed-constant header is highly sensitive to numbering drift. A wrong pad index or alternate-function code still produces a syntactically valid DTB, but it can route the wrong signal onto real hardware with very little diagnostic help. The breadth of the table also makes review difficult because adjacent macro names are repetitive and hardware-specific.

## Test/Build Signals
Build-time success requires only that macro names resolve, so the strongest early signal is whether DTS pinctrl fragments compile without undefined symbols. Real confidence comes from pinmux-dependent peripherals probing correctly on Sky1 boards and, when available, from pinctrl debug dumps showing the intended pad/function combinations.
