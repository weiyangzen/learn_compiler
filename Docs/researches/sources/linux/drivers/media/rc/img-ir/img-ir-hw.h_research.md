# Research: sources/linux/drivers/media/rc/img-ir/img-ir-hw.h

## Purpose
This header defines the contract between the ImgTec hardware-decoder core and its per-protocol timing/scancode modules. It also provides build-time stubs when hardware decoding support is disabled.

## Important APIs/Data Structures
Key data structures are `img_ir_control`, `img_ir_timing_range`, `img_ir_symbol_timing`, `img_ir_free_timing`, `img_ir_timings`, `img_ir_filter`, `img_ir_timing_regvals`, `img_ir_scancode_req`, `img_ir_decoder`, `img_ir_reg_timings`, and `img_ir_priv_hw`. It declares exported protocol descriptors such as `img_ir_nec` and hardware lifecycle APIs such as `img_ir_probe_hw()`, `img_ir_remove_hw()`, `img_ir_setup_hw()`, and `img_ir_isr_hw()`.

## Control Flow
The header itself has no runtime flow, but it shapes the flow in `img-ir-hw.c`: protocol modules fill an `img_ir_decoder`, the hardware core preprocesses it, converts timings to register values, and invokes its optional `scancode()` and `filter()` callbacks from interrupt and filter-setting paths.

## Dependencies
It depends on `<media/rc-core.h>` for protocol bitmaps, `rc_dev`, filter types, and `enum rc_proto`. PM declarations depend on `CONFIG_PM_SLEEP`; implementation availability depends on `CONFIG_IR_IMG_HW`.

## Integration Points
Sibling protocol files include this header to publish their decoder descriptors. `img-ir.h` embeds `struct img_ir_priv_hw` in the top-level private state, and the parent driver dispatches setup, IRQ, and PM work through the declared functions.

## Risks
The bitfield layout of `img_ir_control` is converted manually into hardware masks, so semantic mismatch between comments, protocol definitions, and register programming can break decode. Stubs return `-ENODEV` or no-op when hardware support is disabled, so callers must tolerate mixed raw/hardware configurations.

## Test/Build Signals
Build signals are successful compilation under both `CONFIG_IR_IMG_HW=y/m` and disabled configurations. Runtime validation comes indirectly through each protocol descriptor, hardware protocol switching, filter conversion, wake support, and decoded scancode emission.
