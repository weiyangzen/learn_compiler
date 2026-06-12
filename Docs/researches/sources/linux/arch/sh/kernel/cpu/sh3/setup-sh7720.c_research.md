# Research: sources/linux/arch/sh/kernel/cpu/sh3/setup-sh7720.c

## Purpose
This file defines SH7720 platform setup, covering RTC, two SCIF ports, USB OHCI, USB function controller, CMT, TMU0, and the subtype-specific interrupt-controller registration.

## Important APIs/data structures
- `rtc_device`, `scif0_device`, `scif1_device`, `usb_ohci_device`, `usbf_device`, `cmt_device`, `tmu0_device`: built-in platform devices with resources and platform metadata.
- `sh7720_sci_port_ops`: serial pin helper attached to SCIF devices.
- `vectors` plus `intc_desc`: SH7720 interrupt-controller mapping and descriptor.
- `sh7720_devices[]` and `sh7720_early_devices[]`: normal and early device arrays.

## Control flow
- Device resources and platform-data structs are declared for serial, USB, RTC, and timers.
- `sh7720_devices_setup()` registers the main array at `arch_initcall()` time.
- `plat_early_device_setup()` publishes the early serial/timer subset.
- Later in the file, static interrupt vectors are declared and `plat_irq_setup()` registers the SH7720 INTC descriptor.

## Dependencies
- Platform bus, SH SCI/TMU/CMT/RTC support, and USB platform drivers.
- SH7720 serial pin helper from `serial-sh7720.c`.
- Correct resource mapping for both host and gadget USB blocks.

## Integration points
- Reused for SH7721 as well via the makefile.
- USB host/gadget, serial, RTC, and timer drivers all depend on the devices published here.
- Interrupt delivery relies on the separate vector tables in the bottom half of the file.

## Risks
- The file mixes platform-device setup with IRQ-controller description, increasing maintenance density.
- Shared use across SH7720 and SH7721 can hide variant differences.
- USB resource mistakes can fail only when host or gadget paths are exercised.

## Test/build signals
- Build signal is successful inclusion in SH7720/SH7721 kernels.
- Runtime validation should cover early serial, CMT/TMU timing, RTC, and both USB roles if supported.
- Broken IRQ routing or missing USB probes are likely regression symptoms.

