# Research: sources/linux/arch/m68k/bvme6000/Makefile

## Purpose
This Makefile defines the entire BVME6000 architecture object set for this directory. It declares that BVME board support is composed of `config.o` and `rtc.o`.

## Important APIs/Data Structures
- `obj-y := config.o rtc.o`: unconditional build list for the directory.

## Control Flow
There is no runtime control flow here. Build control flow is simple: when the `arch/m68k/bvme6000` directory is selected, Kbuild always compiles and links `config.c` and `rtc.c` into the kernel image.

## Dependencies
The file depends on Kbuild conventions only. Its direct content implies that BVME6000 machine bring-up lives in `config.c` and user-visible RTC support lives in `rtc.c`.

## Integration Points
This Makefile is the integration point between the directory and the top-level m68k build. Any new BVME source file must be added here to participate in linking.

## Risks
Because the list is unconditional, omissions are the main risk: a new board-support source file can compile in-tree yet never link if it is not added to `obj-y`. Conversely, removing one of the two objects would break either platform setup or RTC support completely.

## Test/Build Signals
- Successful builds should emit compilation and linkage of `config.o` and `rtc.o`.
- There are no conditional feature guards in this file, so any compile failure in those two sources is immediately visible in the BVME build.
- Runtime validation depends on the two linked objects: board initialization from `config.o` and `/dev/rtc` style access from `rtc.o`.
