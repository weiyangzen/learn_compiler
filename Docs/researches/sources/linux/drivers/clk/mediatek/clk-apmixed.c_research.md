# Research: sources/linux/drivers/clk/mediatek/clk-apmixed.c

## Purpose
This file provides a small shared clock implementation for the MediaTek `ref2usb_tx` control block. It wraps a memory-mapped enable sequence as a `clk_hw` so SoC drivers can expose the USB reference transmitter through the common clock framework.

## Important APIs/Data Structures
The core data structure is `struct mtk_ref2usb_tx`, which embeds `struct clk_hw` and a single MMIO base pointer. The exported APIs are `mtk_clk_register_ref2usb_tx()` and `mtk_clk_unregister_ref2usb_tx()`, and the clock behavior is described through `mtk_ref2usb_tx_ops`.

## Control Flow
Registration allocates the wrapper object, fills `clk_init_data`, and calls `clk_hw_register()`. Runtime enable follows a strict bit-setting order in `mtk_ref2usb_tx_prepare()`: set `REF2USB_TX_EN`, wait 100 microseconds, then set LPF and output-enable bits; disable clears the full mask at once, while `is_prepared` checks that all three bits are set.

## Dependencies
The file depends on the generic clock framework, `readl()/writel()` MMIO accessors, `udelay()`, and helper definitions from `clk-mtk.h`. It assumes the caller supplies a valid register pointer for the hardware block.

## Integration Points
SoC-specific drivers can call the exported register/unregister helpers while constructing larger clock trees. The implementation plugs into the normal CCF lifetime rules and returns a standard `clk_hw` handle suitable for onecell providers.

## Risks
The enable sequence is hardware-order-sensitive; removing the delay or changing bit order could break USB transmitter startup. There is also no register discovery or bounds checking here, so a wrong base address from a caller becomes a direct MMIO bug.

## Test/Build Signals
Build success requires the shared MediaTek clock helpers and standard CCF headers. At runtime, the observable signals are successful registration, accurate prepared-state reporting, and correct toggling of the transmitter bits during consumer prepare/unprepare calls.
