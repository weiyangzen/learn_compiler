# Research: sources/linux/drivers/clk/sunxi-ng/ccu_reset.h

## Purpose
This header defines the reset-map and reset-controller state structures used by the SUNXI CCU framework.

## Important APIs/Data Structures
- `struct ccu_reset_map` maps a reset ID to a register offset and bit mask.
- `struct ccu_reset` holds the MMIO base, reset-map pointer, shared spinlock, and embedded `reset_controller_dev`.
- `rcdev_to_ccu_reset()` is the downcast helper.
- Declares exported `ccu_reset_ops`.

## Control Flow
- No runtime logic exists here.
- The structures are filled by `ccu_common.c` during probe and then consumed by `ccu_reset.c`.

## Dependencies
- Linux reset-controller and spinlock headers.

## Integration Points
- Included by modern SoC-specific CCU files and the common registration layer.
- Forms the bridge between clock-provider registration and reset-controller publication.

## Risks
- Reset IDs are just array indices into `reset_map`; descriptor/table drift will misroute reset operations.

## Test/Build Signals
- Build signal is successful use by `ccu_common.c` and `ccu_reset.c`.
- Runtime signal is indirect through correct reset-controller behavior.
