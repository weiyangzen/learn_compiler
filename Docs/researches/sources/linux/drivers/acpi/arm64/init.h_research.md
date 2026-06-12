# Research: sources/linux/drivers/acpi/arm64/init.h

## Purpose
This header declares the arm64 ACPI subsystem initializers used by `init.c`.

## Important APIs/data structures
- Function prototypes: `acpi_agdi_init()`, `acpi_apmt_init()`, `acpi_iort_init()`, and `acpi_amba_init()`.
- It also includes `<linux/init.h>` so the `__init` annotations are available.

## Control flow
- There is no executable logic; the file provides compile-time linkage between the dispatcher in `init.c` and the subsystem implementation files.

## Dependencies
- Depends only on the kernel init annotation definitions.

## Integration points
- Included by `init.c` and by specific implementation files that want the shared initializer declarations.

## Risks
- The main risk is declaration drift: if a subsystem initializer signature changes and this header is not updated, the compiler will catch it.

## Test/build signals
- Build-time type checking is the relevant signal for this file.
- There are no runtime signals.
