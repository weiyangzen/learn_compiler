# Research: sources/linux/drivers/ntb/test/Kconfig

## Purpose
This Kconfig file defines build-time options for NTB test and diagnostic clients: pingpong, debug tool, raw performance testing, and MSI testing.

## Important APIs/data structures
It declares four tristate symbols: `NTB_PINGPONG`, `NTB_TOOL`, `NTB_PERF`, and `NTB_MSI_TEST`. `NTB_MSI_TEST` depends on `NTB_MSI`; the other options have no explicit dependencies in this file. The help text describes each module's test role and defaults user guidance to N.

## Control flow
Kconfig has no runtime control flow. During kernel configuration, selecting a symbol makes the corresponding object eligible for compilation through the sibling Makefile. The MSI test option is hidden or unavailable unless the generic NTB MSI library is enabled.

## Dependencies
This file depends on the wider NTB Kconfig context to source it and on the Makefile names matching the symbols. It also implicitly depends on the NTB core and debugfs-capable runtime for the selected test clients, although those dependencies are not expressed here except for `NTB_MSI_TEST`.

## Integration points
The symbols are consumed by `sources/linux/drivers/ntb/test/Makefile` to build `ntb_pingpong.o`, `ntb_tool.o`, `ntb_perf.o`, and `ntb_msi_test.o`. Users interact with the selected modules through kernel module loading and debugfs nodes created by the individual clients.

## Risks
The broad tristate options do not encode all runtime prerequisites, so a module can build but still fail to probe on hardware lacking doorbells, scratchpads, messages, memory windows, or debugfs. The MSI test has the clearest dependency because it selects only when `NTB_MSI` is present.

## Test/build signals
Build signal is the appearance of the matching `.o` or module when the config symbol is set to y or m. Runtime test signals are defined by the selected client modules, usually under `/sys/kernel/debug/ntb_pingpong`, `/sys/kernel/debug/ntb_tool`, `/sys/kernel/debug/ntb_perf`, or `/sys/kernel/debug/ntb_msi_test`.
