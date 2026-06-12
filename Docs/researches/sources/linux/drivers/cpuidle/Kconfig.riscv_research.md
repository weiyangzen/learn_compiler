# Research: sources/linux/drivers/cpuidle/Kconfig.riscv

## Purpose
This file defines the RISC-V SBI-based cpuidle configuration entry.

## Important APIs/Data Structures
- `config RISCV_SBI_CPUIDLE` is the single symbol in the file.
- It selects `DT_IDLE_STATES`, `CPU_IDLE_MULTIPLE_DRIVERS`, and `DT_IDLE_GENPD` when generic PM domains are available.

## Control Flow
- Enabling the symbol compiles the SBI cpuidle implementation and ensures the DT idle-state infrastructure required by that driver is available.

## Dependencies
- Depends on `RISCV_SBI`.
- Optionally integrates with PM generic domains via `DT_IDLE_GENPD`.

## Integration Points
- Sourced from the parent cpuidle Kconfig and mapped in `drivers/cpuidle/Makefile` to the RISC-V cpuidle object.
- Mirrors the PSCI-style pattern used on ARM: firmware-based idle plus optional hierarchical DT support.

## Risks
- Hidden feature selection means DT topology support changes can alter runtime behavior without any change to the visible symbol itself.

## Test/Build Signals
- Build signal is compilation of the RISC-V SBI cpuidle driver.
- Runtime validation should include DT idle-state parsing and, when enabled, hierarchical PM-domain behavior.
