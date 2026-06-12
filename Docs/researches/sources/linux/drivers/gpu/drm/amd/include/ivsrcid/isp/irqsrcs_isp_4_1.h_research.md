# Research: sources/linux/drivers/gpu/drm/amd/include/ivsrcid/isp/irqsrcs_isp_4_1.h

## Purpose

This header defines ISP 4.1 interrupt source IDs for image signal processor semaphore, ring-buffer, MIPI, I2C, flash, and debug events.

## Important APIs/Data Structures

- Macros follow `ISP_4_1__SRCID__NAME`.
- Semaphore timeout entries include wait-fail, wait-incomplete, and signal-incomplete events.
- Ring-buffer source IDs track base-address and write-pointer changes for ring buffers 5 through 16.
- Peripheral/debug entries include `ISP_MIPI0`, `ISP_MIPI1`, `ISP_I2C0`, `ISP_I2C1`, `ISP_FLASH0`, `ISP_FLASH1`, and `ISP_DEBUG`.

## Control Flow

There is no executable code. ISP interrupt handling code maps incoming IV source IDs to queue update, semaphore timeout, peripheral, or debug handling paths.

## Dependencies

The file has no includes and depends on the ISP 4.1 hardware interrupt source allocation. The ring-buffer IDs are not strictly sequential in ring number order, so consumers must use the named macros.

## Integration Points

This file integrates with ISP queue/ring management, camera or imaging pipeline control, MIPI/I2C peripheral handling, flash event handling, and firmware/debug interrupt reporting in AMDGPU ISP support.

## Risks

Ring-buffer source IDs wrap from higher numeric values back to `0x00` through `0x0F` for ring buffers 9 through 16, so arithmetic assumptions based on ring number would be unsafe. Misclassification can lead to missed queue updates or unhandled semaphore timeouts.

## Test/Build Signals

Build signal: ISP 4.1 interrupt handlers should resolve source macros without needing other headers. Runtime signal: ring-buffer write-pointer interrupts and peripheral events should map to the expected rings/devices during ISP bring-up or firmware tests.
