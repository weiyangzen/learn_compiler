# Research: sources/linux/drivers/usb/dwc2/debug.h

## Purpose
`debug.h` declares the DWC2 debugfs lifecycle API and provides no-op stubs when debugfs support is disabled.

## Important APIs/Data Structures
- When `CONFIG_DEBUG_FS` is enabled, it declares `dwc2_debugfs_init(struct dwc2_hsotg *hsotg)` and `dwc2_debugfs_exit(struct dwc2_hsotg *hsotg)`.
- When debugfs is disabled, inline stubs return success for init and do nothing for exit.
- The only data structure referenced is the shared `struct dwc2_hsotg`.

## Control Flow
There is no runtime logic beyond conditional compilation. Callers can invoke the init/exit functions unconditionally; the header resolves those calls to real debugfs code or stubs based on `CONFIG_DEBUG_FS`.

## Dependencies
This header depends on the forward visibility of `struct dwc2_hsotg`, normally supplied through `core.h` users. Real implementations live in `debugfs.c`, which is also gated by the Makefile's `CONFIG_DEBUG_FS` condition.

## Integration Points
Platform or core initialization code can include this header to create or remove DWC2 debugfs entries without duplicating `#ifdef CONFIG_DEBUG_FS` checks. The API integrates with `hsotg->debug_root` and `hsotg->regset` when debugfs is present.

## Risks
The success-returning stub means callers cannot distinguish "debugfs disabled" from "debugfs initialized." That is acceptable for optional diagnostics but would be wrong for required functionality. The header and Makefile must remain aligned so real declarations are only needed when `debugfs.o` is built.

## Test/Build Signals
Build with `CONFIG_DEBUG_FS=y` to link the real functions, and with `CONFIG_DEBUG_FS=n` to verify the inline stubs satisfy callers. Runtime debugfs validation belongs to `debugfs.c`; this header's signal is successful conditional compilation.
