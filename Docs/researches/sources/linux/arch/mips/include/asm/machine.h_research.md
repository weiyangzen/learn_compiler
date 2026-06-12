# Research: sources/linux/arch/mips/include/asm/machine.h

## Purpose
This header defines the machine-description abstraction used by modern MIPS board detection and FDT fixup code. It lets platform code register machine descriptors, match them against a flattened device tree, and optionally apply fixups or measure timer frequency.

## Important APIs/data structures
- `struct mips_machine`: machine descriptor with fields for DT match table, built-in FDT blob, fallback detection hook, FDT fixup hook, and high-precision timer frequency measurement.
- `MIPS_MACHINE(name)`: places a descriptor into the `.mips.machines.init` linker section.
- `for_each_mips_machine(mach)`: iterates over that linker-defined section.
- `mips_machine_is_compatible()`: inline compatibility checker against the root node of an FDT.
- `struct mips_fdt_fixup`: describes a single FDT mutation step with an `apply` callback and human-readable description.
- `apply_mips_fdt_fixups()`: external helper that copies and applies a sequence of fixups.

## Control flow
Typical boot-time flow is:
1. Platform code instantiates one or more `struct mips_machine` objects via `MIPS_MACHINE`.
2. Early boot iterates them with `for_each_mips_machine`.
3. `mips_machine_is_compatible()` checks DT root compatibility strings, or board code may use `detect()`.
4. The chosen machine may supply `fixup_fdt()` and `measure_hpt_freq()` hooks.
5. `apply_mips_fdt_fixups()` walks an array until a sentinel entry with `NULL apply`.

## Dependencies
- Includes `<linux/libfdt.h>` and `<linux/of.h>`.
- Depends on linker symbols `__mips_machines_start` and `__mips_machines_end`.
- Uses libfdt's `fdt_node_check_compatible()`.

## Integration points
- Central to DT-based machine selection in the MIPS boot path.
- Connects platform FDT shims and fixup logic to generic early boot.
- The `measure_hpt_freq` hook feeds timekeeping initialization.

## Risks
- The section-based registration model is easy to break with linker or `__used` mistakes.
- Compatibility checking only consults the DT root node, so malformed or incomplete DTs can cause false negatives.
- Fixup arrays rely on sentinel termination and mutable FDT buffers, making bounds and error handling important.

## Test/build signals
- Build signal is correct linker placement of `.mips.machines.init` entries and successful compilation against libfdt/OF headers.
- Runtime signals include successful machine detection, correct DT fixups, and correct timer-frequency initialization.
