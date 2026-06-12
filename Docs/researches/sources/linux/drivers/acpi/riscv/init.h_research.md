# Research: sources/linux/drivers/acpi/riscv/init.h

## Purpose
This header provides prototypes for RISC-V ACPI init helpers shared across the RISC-V ACPI source files.

## Important APIs/Data Structures
- Declares `riscv_acpi_init_gsi_mapping()`.
- Declares `riscv_acpi_rimt_init()`.

## Control Flow
- No runtime logic; it exists to share `__init`-annotated function declarations.

## Dependencies
- Includes `<linux/init.h>` to expose `__init`.

## Integration Points
- Included by `init.c` and `irq.c`, and conceptually binds the RISC-V ACPI init submodules together.

## Risks
- Minimal. The only meaningful risk is declaration drift versus implementation signatures.

## Test/Build Signals
- Compile-time type checking is the main signal for this file.
