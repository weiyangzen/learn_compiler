# Research: sources/linux/tools/power/cpupower/debug/i386/intel_gsic.c

## Purpose

`intel_gsic.c` probes the BIOS GSIC interrupt call used by legacy SpeedStep SMI support and prints returned command/event details.

## Important APIs and Data Structures

The program uses `struct LRMI_regs`, `LRMI_init()`, and `LRMI_int(0x15, ...)`. It sets EAX to `0x0000E980` and EDX to the `GSIC` signature before the BIOS call.

## Control Flow

After LRMI initialization, it zeroes registers, performs interrupt 0x15, checks whether EAX returns `GSIC`, and prints command port, command value, event port, flags, or fallback register dumps and guidance.

## Dependencies

It depends on liblrmi and the ability to execute real-mode BIOS interrupts from userspace on compatible x86 systems.

## Integration Points

It is linked by the i386 debug Makefile with `-llrmi` and supports diagnosing parameters for the `speedstep-smi` kernel driver.

## Risks

The code targets old BIOS interfaces and may not run on modern protected/UEFI-only systems. The guidance involves SMI parameters that can affect firmware behavior.

## Test and Build Signals

Signals include successful link against liblrmi, either GSIC support output or a register dump, and clean failure when LRMI cannot initialize.
