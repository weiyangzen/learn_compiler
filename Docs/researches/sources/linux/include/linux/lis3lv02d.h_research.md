# Research: sources/linux/include/linux/lis3lv02d.h

## Purpose
Defines platform data for ST LIS3/LIS302 accelerometer-family drivers. The header is a board/firmware contract for configuring click detection, wake/free-fall detection, interrupt routing, filtering, axis remapping, sampling defaults, resource callbacks, and self-test limits.

## Important APIs/Data Structures
`struct lis3lv02d_platform_data` is the only exported type. Its bit fields include `LIS3_CLICK_*`, `LIS3_IRQ*`, `LIS3_WAKEUP_*`, high-pass filter controls, axis mapping constants such as `LIS3_DEV_X` and `LIS3_INV_DEV_X`, and `LIS3_USE_BLOCK_READ`. Callback hooks `setup_resources` and `release_resources` let platform code manage interrupt wiring.

## Control Flow
The header contains no executable flow beyond declarations. Runtime flow is implied: platform code fills the structure, the accelerometer driver reads it during probe, optionally invokes resource callbacks, programs chip registers, and later uses axis/self-test fields while serving input or sensor requests.

## Dependencies
Uses fixed-width kernel integer types such as `s8`, `u16`, and `s16`, expected from common Linux type headers included by includers.

## Integration Points
Integrated by LIS3 bus drivers and board data. `irq_cfg`, `irq_flags1`, `irq_flags2`, and `irq2` connect platform interrupt topology to the device driver.

## Risks
Misconfigured bit masks can route interrupts to the wrong source or polarity. Axis remapping values are signed and can invert orientation. Self-test limits must match the physical part or diagnostics may falsely pass or fail.

## Test/Build Signals
Build coverage comes from accelerometer drivers that include this header. Useful runtime signals are probe success, interrupt delivery, click/wakeup events, and self-test behavior on hardware variants.
