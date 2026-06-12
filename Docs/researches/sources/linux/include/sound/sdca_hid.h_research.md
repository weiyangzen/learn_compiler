# Research: sources/linux/include/sound/sdca_hid.h

## Purpose
This header declares optional SDCA HID support for Human Interface Device entities carried over SDCA/SoundWire. It lets SDCA function parsing attach HID devices and route interrupt reports when `CONFIG_SND_SOC_SDCA_HID` is enabled.

## Important APIs and Data Structures
The active APIs are `sdca_add_hid_device()` and `sdca_hid_process_report()`. They operate on `struct device`, `struct sdw_slave`, `struct sdca_entity`, and `struct sdca_interrupt`, all forward-declared here. When the HID option is disabled, inline stubs return success so generic SDCA code can compile without conditional call sites.

## Control Flow
After SDCA parsing identifies a HID entity, callers can register the HID device with `sdca_add_hid_device()`. Later, SDCA interrupt handling can pass the relevant `sdca_interrupt` to `sdca_hid_process_report()` to decode and submit a HID report. Disabled builds make both steps no-ops.

## Dependencies
The header depends on SDCA entity and interrupt structures from related SDCA headers, SoundWire slave objects, device core objects, and the `CONFIG_SND_SOC_SDCA_HID` Kconfig setting. The actual HID structures live in the SDCA function model and Linux HID subsystem.

## Integration Points
It connects SDCA HIDE entities with the kernel HID layer while allowing SDCA codec or function code to remain agnostic about whether HID support was built. It also integrates with `sdca_interrupts.h`, because report processing is triggered from SDCA interrupt paths.

## Risks
The disabled stubs return `0`, so callers cannot infer whether a HID device was actually created unless they also know the configuration. Interrupt handlers must only pass interrupts associated with valid HIDE report controls. Ownership and report-descriptor data must already be parsed correctly by SDCA function code.

## Test and Build Signals
Build signals include successful compilation with `CONFIG_SND_SOC_SDCA_HID=y/m` and with it disabled. Runtime signals include HID device registration for SDCA HIDE entities, report delivery after SDCA interrupts, and graceful absence of HID devices in disabled builds.
