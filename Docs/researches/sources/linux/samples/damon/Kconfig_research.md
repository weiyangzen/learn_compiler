# Research: sources/linux/samples/damon/Kconfig

## Purpose

Kconfig menu defining selectable DAMON sample modules for working-set estimation, proactive reclamation, and memory tiering.

## Important APIs and Data Structures

Declares `SAMPLE_DAMON_WSSE`, `SAMPLE_DAMON_PRCL`, and `SAMPLE_DAMON_MTIER`, with dependencies on `DAMON`, `DAMON_VADDR`, or `DAMON_PADDR` and help text describing each module.

## Control Flow

When configuring the kernel, the menu exposes three boolean sample options. Selected options drive `samples/damon/Makefile` object inclusion for `wsse.o`, `prcl.o`, and `mtier.o`.

## Dependencies

Depends on the main DAMON subsystem and the address-space operation mode required by each sample.

## Integration Points

Connects user-visible kernel configuration to the DAMON sample modules in this directory.

## Risks

Help text has typos in the MTIER entry; dependency mistakes would allow unusable samples to build or hide valid ones.

## Test and Build Signals

Configuration signal is that each option appears only when its DAMON dependencies are met and selected options produce the matching sample module during build.
