# Research: sources/linux/include/acpi/cppc_acpi.h

## Purpose
Declares the Linux Collaborative Processor Performance Control library interface used by CPU frequency and scheduler-related code to read and write ACPI CPPC registers.

## Important APIs/Data Structures
Important structures include `struct cpc_reg`, `struct cpc_register_resource`, `struct cpc_desc`, `struct cppc_perf_caps`, `struct cppc_perf_ctrls`, `struct cppc_perf_fb_ctrs`, and `struct cppc_cpudata`. The `enum cppc_regs` index order defines the CPC register array contract. APIs include performance capability/control reads and writes, EPP and autonomous-selection helpers, FFH accessors, transition latency, PSD mapping, and AMD preference/boost helpers.

## Control Flow
When `CONFIG_ACPI_CPPC_LIB` is enabled, callers use external library functions. Otherwise inline stubs return `-EOPNOTSUPP`, `-ENODATA`, false, or zero-like values. CPPC register access may use PCC, system memory, integer constants, or FFH paths.

## Dependencies
Includes Linux ACPI, CPUfreq, types, `acpi/pcc.h`, and `acpi/processor.h`. Uses raw spinlocks, kobjects, cpumasks, and ACPI object types.

## Integration Points
Bridges ACPI CPC objects to CPUfreq drivers, scheduler capacity/performance policy, PCC mailbox transport, and processor domain coordination.

## Risks
`enum cppc_regs` order must match parsed CPC package entries. Register space, address width, and PCC completion/error bits must be handled carefully. Stub behavior must be checked by callers.

## Test/Build Signals
Build with `CONFIG_ACPI_CPPC_LIB` exercises real declarations; without it verifies stubs. Runtime signals include valid CPC probing, CPUfreq driver operation, feedback counter reads, and correct EPP/autonomous-mode changes.
