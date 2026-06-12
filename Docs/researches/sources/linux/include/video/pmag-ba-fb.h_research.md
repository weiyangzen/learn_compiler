# Research: sources/linux/include/video/pmag-ba-fb.h

## Purpose
`pmag-ba-fb.h` defines TURBOchannel PMAG-BA Color Frame Buffer resource offsets and Bt459 RAMDAC byte-register offsets.

## Important APIs/Data Structures
The IO memory offsets identify framebuffer memory, Bt459 RAMDAC, IRQ acknowledge, REX option ROM, Bt438 clock reset alias, and total address-space size. Bt459 register offsets include low/high address, data window, and colormap window.

## Control Flow
A PMAG-BA framebuffer driver maps the TURBOchannel resource, accesses framebuffer memory at `PMAG_BA_FBMEM`, acknowledges interrupts through `PMAG_BA_IRQ`, and programs the Bt459 by writing address low/high followed by data or colormap entries through the byte-wide windows.

## Dependencies
The header is self-contained and macro-only. Consumers provide resource mapping and byte-wide IO accessors.

## Integration Points
It integrates with TURBOchannel option probing, PMAG-BA framebuffer memory access, Bt459 palette/cursor programming, interrupt acknowledgement, and optional ROM/clock-chip handling.

## Risks
`PMAG_BA_ROM` and `PMAG_BA_BT438` share the same offset, so access depends on hardware context and intended operation. Bt459 registers are byte-wide and spaced by four bytes; wrong access width can fail. The constants are card-specific and should not be reused for other TURBOchannel framebuffers.

## Test/Build Signals
Build signals are successful PMAG-BA driver compilation with these offsets. Runtime signals include mapped framebuffer writes appearing on screen, palette updates through Bt459, and interrupt acknowledgement through the defined IRQ offset.
