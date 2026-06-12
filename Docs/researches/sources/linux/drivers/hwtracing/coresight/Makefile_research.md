# Research: sources/linux/drivers/hwtracing/coresight/Makefile

## Purpose

This Makefile maps CoreSight Kconfig symbols to object files and composite module object lists, and applies additional warning flags to CoreSight builds.

## Important APIs/data structures

The build file defines `subdir-ccflags-y` warning flags, conditional compiler warning flags in `condflags`, a special `CFLAGS_coresight-stm.o` define, and `obj-$(CONFIG_...)` mappings for every CoreSight component. Composite objects include `coresight-y`, `coresight-tmc-y`, `coresight-etm3x-y`, `coresight-etm4x-y`, `coresight-cti-y`, and `coresight-ctcu-y`.

## Control flow

kbuild first applies the directory warning flags, including supported optional warnings discovered through `cc-option`. It then builds `coresight.o` from the core framework object list when `CONFIG_CORESIGHT` is enabled. Component symbols add sink, link, source, debug, CTI, TRBE, TPDM, TPDA, dummy, CTCU, TNOC, Ultrasoc SMB, and KUnit test objects as enabled by Kconfig.

## Dependencies

Dependency correctness is primarily enforced by `Kconfig`; this Makefile assumes selected symbols are valid. It depends on kbuild support for composite object variables and per-object CFLAGS.

## Integration points

It is the direct build integration for `drivers/hwtracing/coresight/Kconfig`. Module names described in Kconfig help correspond to the object names here, such as `coresight`, `coresight-tmc`, `coresight-etm4x`, and `coresight-cti`.

## Risks

The strict warning flags can reveal issues when compilers gain new diagnostics. Composite object lists must stay synchronized with source files and Kconfig help text. Missing an object from a composite list can produce link errors or incomplete runtime behavior; stale object names break builds. The special STM flag disables trace MMIO for that object and should not be moved casually.

## Test/build signals

Build validation should enable each CoreSight symbol and confirm the expected object or module is produced. W=1-style warning coverage is intentionally strengthened here, so a clean build under supported compilers is a useful signal. Composite module link tests are important for `coresight.o`, TMC, ETM3x, ETM4x, CTI, and CTCU.
