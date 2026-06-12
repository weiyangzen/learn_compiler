# Research: sources/linux/drivers/media/platform/amlogic/meson-ge2d/ge2d-regs.h

## Purpose

This header defines the register offsets, bit fields, format encodings, color maps, command flags, status bits, and ALU helper macros for the Amlogic GE2D hardware block. It is the hardware contract consumed by the GE2D V4L2 mem2mem driver.

## Important APIs/Data Structures

- `GE2D_REG(x)` maps logical register indexes to MMIO byte offsets based on the hardware base offset.
- Control registers include `GE2D_GEN_CTRL0` through `GE2D_GEN_CTRL4`, `GE2D_CMD_CTRL`, and status registers.
- Format constants include `GE2D_FORMAT_*BIT` and multiple `GE2D_COLOR_MAP_*` values for 16-, 24-, and 32-bit formats.
- Clip/window registers define source, destination, and secondary source coordinate programming.
- `GE2D_ALU_*` and helper macros such as `GE2D_ALU_DO_COLOR_OPERATION_LOGIC()` compose blending and logic-operation fields.

## Control Flow

- This header has no executable control flow; it supplies constants that `ge2d.c` combines with `FIELD_PREP()` and `regmap_write()`.
- The driver uses format/color-map definitions when programming `GE2D_GEN_CTRL2`.
- The driver uses clip and start/end register definitions when programming source and destination windows.
- The driver uses ALU helper macros to select copy behavior and alpha handling.
- The driver uses `GE2D_STATUS0` and `GE2D_GE2D_BUSY` in the IRQ handler to determine job completion.

## Dependencies

- Requires Linux bitfield macros such as `BIT()` and `GENMASK()` through including C files.
- Assumes the AXG GE2D register map and command semantics.
- Is directly included by `ge2d.c`.

## Integration Points

- `ge2d.c` consumes DMA base/stride registers, format/color-map fields, command flags, status bits, and ALU macros.
- The Kconfig help mentions additional GE2D capabilities; this header includes scaling and matrix registers that the current C implementation does not fully use.
- Register definitions are suitable for regmap-mmio access configured in `ge2d.c`.

## Risks

- `GE2D_REG(x)` bakes in a base index; incorrect assumptions about SoC register layout would shift every access.
- Many hardware fields are exposed as raw macros without type checking, so callers can compose invalid combinations that still compile.
- The header defines more capability than the current driver implements, which can make it easy to assume unsupported features are already wired.
- Status and command semantics are timing-sensitive; incorrect use can leave jobs busy or cause premature completion.

## Test/Build Signals

- Build signal: `ge2d.c` should compile with all register and field macros resolved.
- Runtime signal: successful format setup and mem2mem job completion validates key control, clip, command, and status definitions.
- Debug signal: regmap traces or hardware register dumps should show expected values in `GEN_CTRL*`, clip/window, base/stride, ALU, and command registers.
- Coverage gap: unused scaling and color-matrix definitions are not validated by the current driver path.
