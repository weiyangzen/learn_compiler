# Research: sources/linux/drivers/acpi/riscv/cpuidle.c

## Purpose
This file provides the RISC-V implementation of the ACPI FFH LPI hooks. It validates RISC-V-specific `_LPI` encodings and enters SBI suspend states when the generic processor idle code selects FFH LPI states.

## Important APIs/Data Structures
- `acpi_cpu_init_idle()` validates all nonzero LPI entries for one CPU.
- `acpi_processor_ffh_lpi_probe()` and `acpi_processor_ffh_lpi_enter()` override the weak generic hooks from `processor_idle.c`.
- FFH encoding rules are expressed through `RISCV_FFH_LPI_TYPE_MASK`, `RISCV_FFH_LPI_RSVD_MASK`, and `RISCV_FFH_LPI_TYPE_SBI`.

## Control Flow
- Probe checks that the processor exists, has LPI data, SBI HSM is supported, and exposes more than the shallow state.
- Each LPI address is validated as an SBI-formatted FFH entry with zeroed reserved bits, then passed through `riscv_sbi_suspend_state_is_valid()`.
- Entry chooses the non-retentive or retentive CPU-idle macro based on `SBI_HSM_SUSP_NON_RET_BIT`.

## Dependencies
- Depends on the generic ACPI processor idle code to discover and store LPI states.
- Uses RISC-V SBI HSM suspend helpers and CPU PM wrappers.

## Integration Points
- This file is reached only when `processor_idle.c` finds `_LPI` data and the active architecture is RISC-V with FFH entry methods.

## Risks
- Firmware-provided FFH LPI encodings must match the RISC-V FFH/SBI specification exactly; invalid addresses disable FFH LPI for that CPU.
- The file assumes the generic layer already filtered states into `pr->power.lpi_states`; malformed ordering there would propagate.

## Test/Build Signals
- Built only with `CONFIG_ACPI_PROCESSOR_IDLE`.
- Coverage should include invalid FFH encodings, invalid SBI suspend states, and both retentive and non-retentive entries.
