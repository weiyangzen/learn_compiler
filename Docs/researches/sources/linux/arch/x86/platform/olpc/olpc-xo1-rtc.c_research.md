# Research: sources/linux/arch/x86/platform/olpc/olpc-xo1-rtc.c

## Purpose
This file registers the XO-1 RTC as a platform `rtc_cmos` device with OLPC-specific alarm register discovery and wakeup integration.

## Important APIs/Data Structures
- `rtc_wake_on()` and `rtc_wake_off()` tie RTC wake capability into the XO-1 PM wake mask.
- `rtc_info` carries customized `cmos_rtc_board_info`, including alarm MSR offsets.
- `xo1_rtc_device` is the synthetic platform device registered at init.

## Control Flow
- `xo1_rtc_init()` looks for an `olpc,xo1-rtc` compatible OF node.
- If present, it reads RTC alarm-related MSRs into `rtc_info`, registers the platform device, disables the legacy RTC path in `x86_platform`, and marks the device wake-capable.

## Dependencies
- Depends on OF device-tree discovery, XO-1 PM exported wake helpers, MC146818 RTC definitions, and x86 MSR access.

## Integration Points
- Supplies the RTC device that the XO-1 SCI code later references by name for wakeup reporting.
- Adjusts `x86_platform.legacy.rtc` to avoid duplicate RTC ownership.

## Risks
- The driver assumes the firmware-provided device-tree compatibility marker is present or has been added by OLPC DT fixups.
- Incorrect MSR contents would misdescribe alarm layout to the generic RTC driver.

## Test/Build Signals
- Built with `CONFIG_OLPC_XO1_RTC`.
- Runtime log `Initializing OLPC XO-1 RTC` indicates activation.
