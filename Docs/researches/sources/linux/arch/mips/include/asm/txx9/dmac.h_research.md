# Research: sources/linux/arch/mips/include/asm/txx9/dmac.h

## Purpose
Describes the Toshiba TXx9 DMA controller platform contract: channel limits, platform-data structures, and the initialization entry point. It is the narrow interface between board setup and the DMA engine driver.

## Important APIs/Data Structures
Callable surface: `txx9_dmac_init`. Key structs: `struct txx9dmac_platform_data`, `struct txx9dmac_chan_platform_data`, `struct platform_device`, `struct txx9dmac_slave`. Prominent macros/constants: `TXX9_DMA_MAX_NR_CHANNELS`.

## Control Flow
The header is declarative; runtime flow occurs through `txx9_dmac_init()` using the platform data structures defined here.

## Dependencies
Direct dependencies: `linux/dmaengine.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Depends on Linux DMAEngine types and is used by TXx9 board/chip setup code to register DMA channels and slave capabilities.

## Risks
Bad platform data misdescribes channel topology or capabilities, leading to probe-time or transfer-time failures.

## Test/Build Signals
Extern or inline entry points exposed here include `txx9_dmac_init`.
