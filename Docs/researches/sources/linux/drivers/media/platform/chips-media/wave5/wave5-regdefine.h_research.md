# Research: sources/linux/drivers/media/platform/chips-media/wave5/wave5-regdefine.h

## Purpose
`wave5-regdefine.h` is the Wave5 VPU register and firmware command ABI definition. It maps command IDs, query options, common registers, decoder registers, encoder registers, reset bits, bus-control registers, and result fields to numeric offsets.

## Important APIs/data structures
The file defines `enum W5_VPU_COMMAND` for firmware commands such as init, sleep, wake, create/destroy instance, init sequence, set framebuffers, picture run, encoder set-param, query, and bitstream update. `enum query_opt` names query subcommands such as get VPU info, get result, update display flag, get/set bitstream pointers, and debug info. Macro groups cover common VCPU/FIO/interrupt/reset/remap registers, product information, command/result status, decoder bitstream/framebuffer/picture/result registers, GDI/backbone bus registers, and encoder sequence/framebuffer/picture/result registers.

## Control flow
This header encodes the register context used by `wave5-hw.c`: write command-specific inputs, issue a command, poll `W5_VPU_BUSY_STATUS`, then read status/result registers. Query commands reuse some offsets for different purposes depending on `W5_QUERY_OPTION`. Framebuffer registration writes groups of luma/chroma/FBC/MV-column addresses. Reset flow uses bus control/status registers before asserting `W5_VPU_RESET_REQ`.

## Dependencies
The header relies on standard bit macros such as `BIT()` being available from included kernel headers in consuming files. Its constants are consumed by the hardware backend and VDI register accessors. Comments document hardware bit layouts for remap, VPU config, user-data flags, picture type, and performance tick registers.

## Integration points
This is the central integration contract between Linux driver code and Wave5 firmware/hardware. `wave5-hw.c` uses it heavily for command submission and result parsing, while `wave5-vdi.h` defines the lower-level read/write wrappers used with these offsets.

## Risks
Many offsets are command-context aliases, so a register name is only correct for the active command or query. Product-specific variants such as `W515_*` and Wave521 backbone registers require callers to branch correctly. Incorrect bit positions can cause invalid reset behavior, wrong feature detection, broken frame layout, or misreported output. Because the file is macro-only, mistakes are usually runtime failures rather than compile errors.

## Test/build signals
Compile coverage checks that all referenced names exist. Runtime signals include successful firmware initialization, expected product/version reads, interrupts enabled for supported codecs, valid sequence/result parsing, and stable reset behavior across Wave515/Wave521-class hardware.
