# Research: sources/linux/drivers/media/rc/img-ir/img-ir.h

## Purpose
This is the top-level private header for the ImgTec IR block. It defines the register map, bit masks, shared private state, and inline MMIO helpers used by both raw and hardware decoder paths.

## Important APIs/Data Structures
Important definitions include register offsets such as `IMG_IR_CONTROL`, `IMG_IR_STATUS`, data registers, timing registers, IRQ registers, and core ID/revision registers. It defines masks for control fields, receive status, timing fields, power modulation, and IRQ bits. `struct img_ir_priv` contains device pointers, IRQ, clocks, register base, spinlock, and embedded raw/hardware private state. `img_ir_write()` and `img_ir_read()` wrap `iowrite32()` and `ioread32()`.

## Control Flow
The header has no standalone flow, but every ImgTec source path uses its offsets and helpers for register programming. The parent driver initializes `img_ir_priv`; raw and hardware subdrivers then coordinate access through `priv->lock`.

## Dependencies
It includes Linux MMIO/spinlock headers and the sibling raw/hardware headers. It expects register accessors to be used only after the parent driver maps `reg_base`.

## Integration Points
`img-ir-raw.c` uses IRQ edge/status fields and raw state. `img-ir-hw.c` uses control, timing, filter, data, and IRQ fields. Protocol files depend on `img-ir-hw.h`, which is included here for the full private object.

## Risks
Register bit definitions are a single source of truth; wrong masks or shifts would affect all decoder modes. The inline helpers do no locking or validation, so callers must hold the correct lock and ensure the MMIO region is live.

## Test/Build Signals
Build signals are successful compilation across raw-only, hardware-only, and combined configurations. Runtime signals are correct IRQ masking/clearing, stable MMIO access, and matching core behavior across raw and decoded modes.
