# Research: sources/linux/drivers/media/platform/arm/mali-c55/mali-c55-registers.h

## Purpose
`mali-c55-registers.h` centralizes Mali-C55 register offsets, interrupt bit identifiers, capability bits, field masks, and helper macros used by the core, ISP, TPG, capture, resizer, params, and stats code.

## Important APIs/Data Structures
- Global registers cover API/product/version/revision, input mode, interrupt mask/clear/status, MCU config, ping/pong selection, blanking, crop window, and capability status.
- `enum mali_c55_interrupts` names all interrupt bits handled or reported by core.
- Capability bits include pong config, WDR, compression, temper, sinter, iridix, CNR, full-resolution scaler, and downscale pipe.
- Config-space register macros define bypass controls, Bayer order, metering, TPG, input width, digital gain, sensor offsets, mesh shading, AWB, CCM, AEXP, writer modes, crop/scaler, gamma, and filter coefficient addresses.
- Capture-pipe offsets distinguish full-resolution and downscale register banks.

## Control Flow
The header has no runtime control flow. It supplies constants used by register helper calls. Core code uses global offsets for power, interrupt, and ping/pong management. Context writes in component files use config-space offsets to update the shadow buffer, and capture/resizer code applies per-pipe offsets via `mali_c55_cap_dev_write()`.

## Dependencies
The header includes `<linux/bits.h>` for `BIT()` and `GENMASK()`. All consumers must include it alongside `mali-c55-common.h` or other kernel headers that provide integer types.

## Integration Points
- Used by every Mali-C55 implementation file in this work item.
- Defines the hardware contract between V4L2/media graph operations and actual MMIO/config-space writes.
- Matches UAPI parameter blocks indirectly: params code maps validated block fields to the masks and offsets here.

## Risks
- The checked snapshot includes `#define MALI_C55_REG_TEST_GEN_CH0_OFF_ON` with no value; if any code uses it, compilation or behavior will fail. The current listed files do not reference that macro.
- `MALI_c55_MESH_STRENGTH_MASK` uses a lowercase `c55`, matching the params file reference but violating naming style and risking typo duplication.
- `MALI_C55_AEXP_IHIST_DISABLE` is defined with `(0x01 << 12)`, the same shift as `MALI_C55_AEXP_HIST_DISABLE`, while its mask is bit 16; this looks semantically suspicious.
- Register constants are untyped macros, so wrong use of global versus config-space offsets is caught only by runtime warnings in helper functions.

## Test/Build Signals
No build was run for this report. Compile validates macro availability. Runtime signals include correct interrupt unmasking/clearing, writer mode programming, TPG enable, crop/scaler programming, ping/pong config writes, and parameter-block register effects.
