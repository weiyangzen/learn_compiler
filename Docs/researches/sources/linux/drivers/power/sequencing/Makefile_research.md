# Research: sources/linux/drivers/power/sequencing/Makefile

## Purpose
Builds the power sequencing core and selected provider drivers.

## Important APIs/Data Structures
Important Kbuild rules are `obj-$(CONFIG_POWER_SEQUENCING) += pwrseq-core.o`, `pwrseq-core-y := core.o`, and provider mappings for `pwrseq-qcom-wcn.o`, `pwrseq-thead-gpu.o`, and `pwrseq-pcie-m2.o`.

## Control Flow
Kbuild creates the composite `pwrseq-core` object from `core.o` when the subsystem is enabled, then adds provider modules/objects according to their Kconfig symbols.

## Dependencies
Depends on the sequencing Kconfig symbols and the source files in this directory.

## Integration Points
This file integrates the exported core APIs with concrete providers. Consumers elsewhere link against `pwrseq-core` symbols when `CONFIG_POWER_SEQUENCING` is enabled.

## Risks
A provider object can be enabled only if the core is available through the menu hierarchy. Stale object names or missing composite entries would lead to unresolved exported pwrseq symbols.

## Test/Build Signals
Build tests should enable the core alone, each provider individually, and all providers together to ensure object mappings and exported symbols resolve.
