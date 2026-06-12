# Research: sources/linux/arch/mips/include/asm/pci/bridge.h

## Purpose
This header models the SGI Bridge/XBridge ASIC used to connect the MIPS widget fabric to PCI or GIO devices. It provides the register map, address-translation-entry format, configuration-space layout, and a large set of register offsets and bit definitions for low-level bridge drivers.

## Important APIs/Data Structures
The central structures are `struct bridge_regs`, which overlays the hardware register block, and `struct bridge_err_cmdword`, which decodes error command words. Important macros include ATE helpers such as `mkate`, address-space constants like `BRIDGE_CONFIG_BASE`, `BRIDGE_TYPE0_CFG_DEV`, `BRIDGE_DEVIO(x)`, and hardware identifiers like `BRIDGE_WIDGET_PART_NUM` and `XBRIDGE_WIDGET_PART_NUM`.

## Control Flow
The header itself is declarative, but it implies several operational flows. Software maps a `struct bridge_regs` over the bridge MMIO space, uses the typed register arrays for device windows, config spaces, interrupt routing, and ATE RAM, and programs translation entries with `mkate()` using target address, widget ID, and attribute bits. Error handling code can decode command words using `bridge_err_cmdword`.

## Dependencies
Dependencies include Linux integer and PCI types plus SGI widget types from `asm/xtalk/xwidget.h` and `asm/sn/types.h`. The register layout also assumes the widget-layer constants such as `WIDGET_ID` are already defined.

## Integration Points
This file is the hardware contract for bridge-hosted PCI enumeration, interrupt routing, and DMA translation on SGI systems. Board code and bridge drivers use its offsets and register structure to touch configuration space, IO windows, response buffers, and error status.

## Risks
The risk surface is high because this is an MMIO layout header. Any incorrect field offset, access width, or ATE attribute composition can break bus enumeration or DMA. The mixed-width configuration-space unions and the special `b_devio()` mapping for 2 MB versus 1 MB windows are easy places to make mistakes.

## Test/Build Signals
Build signals come from successful use in bridge-driver code and struct-offset consistency with hardware documentation. Runtime signals would include successful PCI config access, working interrupt delivery, and correct DMA translation through internal or external ATE RAM.
