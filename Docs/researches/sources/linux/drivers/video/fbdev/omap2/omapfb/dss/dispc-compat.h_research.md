# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/dispc-compat.h

## Purpose
This header declares the compatibility APIs exported by `dispc-compat.c` to other DSS files. It provides synchronous manager enable/disable helpers, a wait-for-DISPC-IRQ helper, and lifecycle hooks for the compatibility IRQ layer.

## Important APIs/Data Structures
- `dispc_mgr_enable_sync(enum omap_channel channel)` synchronously enables an LCD or DIGIT manager output.
- `dispc_mgr_disable_sync(enum omap_channel channel)` synchronously disables an LCD or DIGIT manager output and waits for appropriate frame completion signals.
- `omap_dispc_wait_for_irq_interruptible_timeout(u32 irqmask, unsigned long timeout)` waits for a selected DISPC IRQ mask using an interruptible timeout.
- `dss_dispc_initialize_irq()` initializes compatibility IRQ handling.
- `dss_dispc_uninitialize_irq()` releases compatibility IRQ handling.
- The file defines no data structures; it is a narrow declaration boundary.

## Control Flow
Including files call `dss_dispc_initialize_irq()` during compatibility setup, use the synchronous manager and wait-for-IRQ helpers while applying display changes, and call `dss_dispc_uninitialize_irq()` during teardown. The actual control flow and locking live in `dispc-compat.c`.

## Dependencies
- The prototypes depend on `enum omap_channel` and `u32` definitions being available through prior includes, normally from OMAP DSS headers and Linux integer types.
- Implementations require low-level DISPC functions and the compatibility IRQ machinery.

## Integration Points
- `apply.c` includes this header to initialize IRQ handling, wait for GO/vsync-related events, and synchronously enable or disable managers.
- The header keeps the compatibility layer's implementation private while allowing the apply engine to use only the required entry points.

## Risks
- Because the header does not include its own type dependencies, include order matters.
- These APIs are synchronous/blocking except for initialization teardown, so callers must avoid atomic context.
- The helpers only understand LCD managers and the DIGIT channel; unsupported channels warn in the implementation.

## Test and Build Signals
- Build validation should catch include-order issues and mismatches between this header and `dispc-compat.c`.
- Runtime validation is indirect through manager enable/disable, IRQ waits, and compatibility init/uninit tests.
