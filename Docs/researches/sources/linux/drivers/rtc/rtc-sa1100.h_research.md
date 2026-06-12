# Research: sources/linux/drivers/rtc/rtc-sa1100.h

## Purpose
This header defines the shared private state and initializer prototype for the SA1100-family RTC driver.

## Important APIs and Data Structures
`struct sa1100_rtc` contains the synchronization lock, MMIO pointers for counter, alarm, status, and trim registers, two IRQ numbers, the `struct rtc_device`, and the clock handle. The header also declares `sa1100_rtc_init(struct platform_device *pdev, struct sa1100_rtc *info)`.

## Control Flow
The header has no executable control flow. It supports the C driver by making the common state layout and initialization entry point visible to any platform-specific implementation that prepares a `struct sa1100_rtc`.

## Dependencies
It forward declares `struct clk` and `struct platform_device`, includes `linux/kernel.h`, and assumes users include the kernel types needed for `spinlock_t`, `void __iomem`, and `struct rtc_device` through their normal driver headers.

## Integration Points
The integration point is the exported initializer in `rtc-sa1100.c`. External code can populate MMIO pointers, IRQs, RTC allocation, and clock data in `struct sa1100_rtc`, then delegate RTC core registration and hardware setup to `sa1100_rtc_init()`.

## Risks
Because the structure exposes raw register pointers, callers must assign offsets correctly for the exact SoC variant. Missing or stale fields can cause the common initializer or IRQ path to access invalid hardware. Any layout change is ABI-like within this driver family.

## Test and Build Signals
The header should compile cleanly through `rtc-sa1100.c` and any other consumer of `sa1100_rtc_init()`. A useful review signal is that all fields used by the common code are initialized before the initializer is called.
