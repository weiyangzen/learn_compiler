# Research: sources/linux/drivers/gpu/drm/i915/display/intel_gmbus_regs.h

## Purpose
Defines GPIO and GMBUS register addresses and bit fields for the i915 display I2C/GMBUS controller.

## Important APIs/Data Structures
- `GPIO(display, gpio)` addresses GPIO control registers with clock/data direction, value, input, and pull-up-disable bits.
- `GMBUS0` selects pin/rate and special modes such as Aksv and byte-count override.
- `GMBUS1` holds command/cycle, byte count, slave index/address, read/write, ready, and clear-interrupt bits.
- `GMBUS2` exposes status bits such as in-use, wait phase, timeout, interrupt, ready, NAK, and active.
- `GMBUS3` is the data buffer, `GMBUS4` interrupt enables, and `GMBUS5` 2-byte index support.

## Control Flow
No executable control flow. The bit fields support hardware transfer sequencing: select pin/rate, issue wait/index/stop cycles, move data through GMBUS3, poll status, enable wake interrupts, and clear errors.

## Dependencies
Includes `intel_display_reg_defs.h` for `_MMIO`. Addressing depends on `display->gmbus.mmio_base`.

## Integration Points
Consumed by `intel_gmbus.c` and any low-level display code touching GMBUS/GPIO registers.

## Risks
Wrong MMIO base or bit definitions can break DDC on entire platform families. Byte count limits differ by generation, and the command/status bit meanings are used in error-sensitive retry paths.

## Test/Build Signals
Build catches macro availability. Runtime validation includes GMBUS adapter transfers, GPIO bit-bang fallback, NAK/timeout handling, and HDCP Aksv special transfer.
