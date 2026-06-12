# Research: sources/linux/drivers/staging/media/atomisp/pci/system_global.h

## Purpose
This header describes the global AtomISP hardware topology shared by host, SP, and ISP support code. It assigns IDs, counts, bus widths, memory IDs, and ISP2400/ISP2401 input-system device identities.

## Important APIs/Data Structures
It defines DMA workaround flags, maximum burst lengths, HRT bus width/byte macros, and many ID enums: DDR, ISP, SP, MMU, DMA, GDC, VAMEM/BAMEM/HMEM, IRQ, FIFO monitor, GP device/timer, GPIO, timed controller, input formatter/system, RX, MIPI ports, sub-systems, ISP memory classes, ISYS IRQ, IBUF, Stream2MMIO, CSI frontend/backend/lane, ISYS2401 DMA, pixel generator, and input-system ports.

## Control Flow
There is no runtime control flow. This file is a compile-time contract used to size arrays and route low-level register access by logical hardware ID.

## Dependencies
It depends on `hive_isp_css_defs.h`, CSS type support, and legacy `hive_types.h`.

## Integration Points
`system_local.h/c` use these counts to declare and define base-address arrays. Many AtomISP device access layers use these IDs when programming MMU, DMA, GDC, input formatter, CSI, and pixel-generator hardware.

## Risks
The values are hardware ABI and array sizing inputs. A mismatched count or ID order can index the wrong base address. The header mixes common and ISP2401-specific topology, so callers must still branch correctly by hardware generation.

## Test and Build Signals
Build signals include successful sizing of all base-address arrays. Runtime signals include correct hardware block selection, stable DMA burst behavior, and no out-of-range ID access during stream startup.
