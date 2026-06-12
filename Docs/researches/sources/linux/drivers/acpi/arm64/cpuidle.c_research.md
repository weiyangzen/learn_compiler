# Research: sources/linux/drivers/acpi/arm64/cpuidle.c

## Purpose
This file provides arm64-specific ACPI FFH low-power idle support by validating PSCI-backed LPI states and exposing the actual FFH idle-entry routine.

## Important APIs/data structures
- `acpi_processor_ffh_lpi_probe()` is the public probe-time validation hook.
- `acpi_processor_ffh_lpi_enter()` is the architecture-specific idle-entry implementation.
- `psci_acpi_cpu_init_idle()` validates per-CPU ACPI LPI state encodings against PSCI expectations.

## Control flow
- Probe fetches the ACPI processor object for the CPU, confirms LPI support and an initialized `psci_ops.cpu_suspend`, then validates every non-zero-power-state LPI address as a legal PSCI power state.
- Idle entry extracts the PSCI state from the LPI address and chooses retention or non-retention entry macros based on `arch_flags`.

## Dependencies
- Depends on ACPI processor data, PSCI suspend hooks, CPU PM wrappers, and cpuidle infrastructure.

## Integration points
- Called by the generic ACPI processor idle framework on arm64 systems using FFH low-power idle states.

## Risks
- Invalid firmware-supplied PSCI state values cause the entire FFH idle probe for that CPU to fail.
- The implementation assumes the upper 32 bits of the ACPI LPI address are zero as required by the Arm FFH spec.

## Test/build signals
- Build inclusion is controlled by `CONFIG_ACPI_PROCESSOR_IDLE`.
- Runtime failures show up as warnings for invalid PSCI power states or unsupported PSCI suspend hooks.
