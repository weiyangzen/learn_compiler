# Research: sources/linux/drivers/bcma/Makefile

## Purpose

This `Makefile` assembles the BCMA bus subsystem from the generic bus core plus optional host and per-core support files. It is the build manifest that maps Kconfig selections to the compiled `bcma.o` aggregate.

## Important APIs/Data Structures

- `bcma-y` always includes the shared core pieces such as `main.o`, `scan.o`, `core.o`, `sprom.o`, `driver_chipcommon.o`, `driver_chipcommon_pmu.o`, and `driver_chipcommon_b.o`.
- Conditional object lists add optional support:
  - flash drivers
  - PCI and PCIe drivers
  - MIPS, GMAC common, GPIO
  - PCI and SoC host backends
- `obj-$(CONFIG_BCMA) += bcma.o` exports the final subsystem object.
- `ccflags-$(CONFIG_BCMA_DEBUG) := -DDEBUG` enables extra debug logging across the subsystem.

## Control Flow

- Kbuild expands each conditional object assignment based on the corresponding Kconfig symbol.
- All selected pieces are folded into the `bcma.o` composite, which becomes part of the kernel or a module depending on `CONFIG_BCMA`.

## Dependencies

- Consumes the symbols defined in `sources/linux/drivers/bcma/Kconfig`.
- Depends on several unlisted companion files (`main.c`, `scan.c`, `sprom.c`, host and PCI files) in addition to the listed ones.

## Integration Points

- This file is the binding layer between BCMA configuration policy and concrete implementation files.
- The `DEBUG` flag directly affects the verbosity of subsystem logging macros referenced from `bcma_private.h`.

## Risks

- Because the listed source files are only a subset of the total BCMA build, build breakage can arise from mismatch between prototypes here and code in unlisted companion objects.
- Conditional inclusion means some source files are compiled in rarely used configurations only, which can hide regressions.

## Test/Build Signals

- The object list is the main build signal for the subsystem.
- If a BCMA feature is enabled in Kconfig but its object is missing from this file, it will not link into `bcma.o`; this file is the place to verify that mapping.
