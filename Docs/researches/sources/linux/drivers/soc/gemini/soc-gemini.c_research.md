# Research: sources/linux/drivers/soc/gemini/soc-gemini.c

## Purpose
This file performs early Cortina Gemini SoC setup. It identifies Gemini hardware, reads the SoC revision, and programs default bus arbitration priority and burst size through the Gemini syscon.

## Important APIs and Data Structures
The only function is `gemini_soc_init`, registered with `subsys_initcall`. It uses a `regmap` found by compatible `cortina,gemini-syscon` and constants for `GLOBAL_WORD_ID` and `GEMINI_GLOBAL_ARB1_CTRL`.

## Control Flow
At subsystem init, the function returns immediately unless the machine compatible is `cortina,gemini`. On Gemini, it looks up the syscon regmap, reads the word-id revision register, computes a default arbitration value favoring GMAC0 and GMAC1 with a burst size of `0x20`, updates the arbitration control register, and logs the SoC and revision.

## Dependencies
The file depends on OF machine compatibility, MFD syscon, regmap, and initcall infrastructure.

## Integration Points
It integrates with the Gemini syscon device tree node and affects BUS2 backplane arbitration used by DMA, Ethernet, USB, PCI, and related masters.

## Risks
A missing syscon causes init failure return. The arbitration policy is fixed and may not match every board workload. Since this is an initcall, failures are visible during boot rather than device probe.

## Test and Build Signals
Build the object and boot on `cortina,gemini` hardware or emulation. Positive runtime signals are the revision log and expected bits in `GEMINI_GLOBAL_ARB1_CTRL`; non-Gemini systems should show no effect.
