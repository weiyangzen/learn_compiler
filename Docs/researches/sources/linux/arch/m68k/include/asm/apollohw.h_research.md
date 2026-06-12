# Research: sources/linux/arch/m68k/include/asm/apollohw.h

## Purpose
This header is the Apollo workstation hardware map for m68k Linux. It defines register layouts and physical-address globals for serial controllers, RTC, PICs, CPU control, timers, and ISA-to-memory translation helpers.

## Important APIs/Data Structures
The main structures are `struct SCN2681` for the DUART and `struct mc146818` for the RTC. Important globals include `apollo_model` and the physical-address variables `sio01_physaddr`, `sio23_physaddr`, `rtc_physaddr`, `pica_physaddr`, `picb_physaddr`, `cpuctrl_physaddr`, and `timer_physaddr`. Access macros like `sio01`, `sio23`, `rtc`, `cpuctrl`, `pica`, `picb`, `apollo_timer`, and `addr_xlat_map` resolve those globals against `IO_BASE`. `isaIO2mem()` encodes the Apollo ISA I/O translation scheme.

## Control Flow
There are no functions here. Runtime code first determines the machine model, initializes the physical-address globals accordingly, then uses the volatile MMIO macros to talk to the DUART, RTC, interrupt controllers, and timer hardware.

## Dependencies
The file depends on `linux/types.h` and `asm/bootinfo-apollo.h`, plus Apollo platform setup that fills in the physical-address globals.

## Integration Points
Apollo serial, clock, IRQ, timer, and legacy I/O code all use this header. It is a platform root header similar in role to `amigahw.h` and `atarihw.h`.

## Risks
The late-bound physical-address globals make initialization order important: using the macros before the globals are set yields invalid MMIO. The struct layout for `SCN2681` also assumes exact register spacing from the hardware data sheet.

## Test/Build Signals
Build signals are successful inclusion by Apollo platform code. Runtime signals are correct serial console, RTC access, interrupt behavior, and timer operation on supported Apollo machines.
