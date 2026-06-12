# Research: sources/linux/arch/s390/appldata/Makefile

## Purpose
This Makefile wires the s390 appldata base infrastructure and record-specific modules into the architecture build.

## Important APIs/Data Structures
The meaningful variables are `obj-$(CONFIG_APPLDATA_BASE)`, `obj-$(CONFIG_APPLDATA_MEM)`, `obj-$(CONFIG_APPLDATA_OS)`, and `obj-$(CONFIG_APPLDATA_NET_SUM)`.

## Control Flow
The base infrastructure object is built when `CONFIG_APPLDATA_BASE` is enabled. The memory, OS, and network summary collectors are each independently built when their respective Kconfig symbols are enabled.

## Dependencies
It depends on the appldata Kconfig symbols defined in `arch/s390/Kconfig`.

## Integration Points
This file connects the appldata sources in the listed set to the architecture build graph and lets the record-specific modules reuse the shared base implementation.

## Risks
The main risk is configuration skew: record modules depend on the base infrastructure symbol and would be meaningless without it.

## Test/Build Signals
Object selection under the expected appldata Kconfig combinations is the primary build signal.
