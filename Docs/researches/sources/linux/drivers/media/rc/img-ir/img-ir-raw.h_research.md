# Research: sources/linux/drivers/media/rc/img-ir/img-ir-raw.h

## Purpose
This header declares the ImgTec raw-decoder private state and lifecycle functions, with no-op stubs for builds without raw support.

## Important APIs/Data Structures
`struct img_ir_priv_raw` contains the raw `rc_dev`, a timer used to echo idle samples, and `last_status` for edge de-duplication. The header exposes `img_ir_raw_enabled()`, `img_ir_isr_raw()`, `img_ir_setup_raw()`, `img_ir_probe_raw()`, and `img_ir_remove_raw()`.

## Control Flow
The enabled build path lets the parent driver probe, set up, dispatch interrupts, and remove the raw receiver. The disabled path compiles the same callers against stubs: enabled checks return false, setup/ISR/remove are empty, and probe returns `-ENODEV`.

## Dependencies
It forward-declares `struct img_ir_priv` and relies on rc-core and timer types being available through includers. The implementation is selected by `CONFIG_IR_IMG_RAW`.

## Integration Points
`img-ir.h` embeds `struct img_ir_priv_raw` inside the top-level private object. `img-ir-raw.c` implements the declarations, and the parent driver can support hardware scancode mode, raw mode, or both depending on configuration.

## Risks
The empty stub structure changes available state at compile time, so code outside the guarded implementation must only use the public helpers. The disabled probe returning `-ENODEV` must be handled as an optional feature rather than a fatal parent-driver error when hardware decode remains available.

## Test/Build Signals
Build should be checked with raw support enabled and disabled. Runtime validation for enabled builds is edge IRQ delivery into rc-core raw decoding; disabled builds should still compile and allow the hardware path to operate.
