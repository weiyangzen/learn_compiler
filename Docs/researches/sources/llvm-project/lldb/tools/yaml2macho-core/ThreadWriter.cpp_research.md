# Research: sources/llvm-project/lldb/tools/yaml2macho-core/ThreadWriter.cpp

## Purpose
Serializes YAML thread/register descriptions into Mach-O `LC_THREAD` load commands for ARM, ARM64, and RISC-V core files.

## Important APIs/data structures
Important helpers are `find_by_name`, `add_reg_value`, `add_reg_value_32`, `add_reg_value_64`, CPU-specific functions `add_lc_threads_armv7`, `add_lc_threads_arm64`, `add_lc_threads_riscv`, and dispatcher `add_lc_threads`. It uses register flavor enums and hard-coded Mach-O thread-state flavor/count constants.

## Control flow
For each thread, the CPU-specific writer computes command size from register-set flavors, writes `LC_THREAD` and `cmdsize`, then emits each recognized register set with flavor, count, and registers in architecture-defined order. Missing registers are serialized as zero.

## Dependencies
Depends on `ThreadWriter.h`, `CoreSpec.h`, `Utility.h`, and LLVM Mach-O CPU constants. The register-number constants are local macros in this file.

## Integration points
Called by `yaml2macho.cpp` before segment and note commands. The emitted LC_THREAD records become part of the Mach-O load command table and give LLDB register state for synthetic core threads.

## Risks
Unknown register names are silently ignored, and missing expected registers become zero, which can hide malformed YAML. Unsupported CPU types abort. Floating-point register flavor is parsed but not emitted by these architecture writers.

## Test/build signals
Signals include correct command sizes, architecture-specific register ordering, and LLDB's ability to load thread state from the generated core.
