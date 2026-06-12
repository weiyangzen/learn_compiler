# Research: sources/linux/drivers/acpi/riscv/Makefile

## Purpose
This Makefile selects which RISC-V ACPI objects are built into the kernel based on configuration symbols.

## Important APIs/Data Structures
- Always-built objects: `rhct.o`, `init.o`, and `irq.o`.
- Conditional objects:
  - `cpuidle.o` under `CONFIG_ACPI_PROCESSOR_IDLE`
  - `cppc.o` under `CONFIG_ACPI_CPPC_LIB`
  - `rimt.o` under `CONFIG_ACPI_RIMT`

## Control Flow
- There is no runtime control flow. Build-time object selection mirrors which RISC-V ACPI subsystems are enabled.

## Dependencies
- Depends on the Kbuild variables exported by the surrounding kernel build.
- Conditional entries align with the ACPI processor-idle, CPPC library, and RIMT config symbols.

## Integration Points
- This file is the build manifest for the RISC-V ACPI directory, linking the Kconfig layer to the runtime code in the listed `.c` files.

## Risks
- Missing or mismatched config guards between this file and the corresponding `.c` code would surface as link errors or dead code.

## Test/Build Signals
- A config matrix build is the primary signal: minimal ACPI RISC-V build, idle-enabled build, CPPC-enabled build, and RIMT-enabled build should all link cleanly.
