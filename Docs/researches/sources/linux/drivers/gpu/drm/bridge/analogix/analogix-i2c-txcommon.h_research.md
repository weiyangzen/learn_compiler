# Research: sources/linux/drivers/gpu/drm/bridge/analogix/analogix-i2c-txcommon.h

## Purpose
This header defines the TX_P2 common register map shared by Analogix I2C-mapped transmitter drivers. It contains device ID, power/reset, video control, status timing, InfoFrame, audio channel status, analog debug, interrupt status/mask, and interrupt control constants.

## Important APIs/Data Structures
- The file is macro-only and exposes no functions or structs.
- Device identity macros include low/high ID and version registers.
- Power/reset macros name module power-down bits for register, HDCP, audio, video, link, and total power domains.
- Video control macros include enable, mute, HPD output, color conversion/range, and timing status registers.
- Interrupt macros include common HPD status bits, DP training-finish status, masks, and pin control.

## Control Flow
The header has no runtime control flow. The ANX78xx driver uses these constants to power modules on/off, assert HPD, validate chip IDs, configure clock timing, handle hotplug and training interrupts, and program AVI InfoFrames.

## Dependencies
- Requires kernel `BIT()` through including C files.
- Complements `analogix-i2c-dptx.h` and ANX78xx receiver-page definitions.

## Integration Points
- Included by `analogix-anx78xx.h`.
- `SP_DEVICE_IDL_REG`, `SP_DEVICE_IDH_REG`, and `SP_DEVICE_VERSION_REG` are used during probe.
- `SP_COMMON_INT_STATUS4_REG`, `SP_HPD_LOST`, and `SP_HPD_PLUG` feed hotplug event handling.
- `SP_DP_INT_STATUS1_REG` and `SP_TRAINING_FINISH` trigger DP output enable after hardware training.

## Risks
- Constants represent low-level hardware ABI; incorrect masks can leave domains powered down, fail HPD propagation, or miss interrupts.
- The naming is shared but still assumes the TX_P2 page layout used by the target Analogix hardware.
- No compile-time validation ties a register to a specific I2C dummy client.

## Test/Build Signals
- Build failures show include or macro regressions.
- Runtime signals include chip detection, clean power sequencing, HPD plug/lost interrupts, and training-finish interrupt handling.
