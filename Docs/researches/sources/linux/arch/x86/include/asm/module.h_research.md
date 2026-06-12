# Research: sources/linux/arch/x86/include/asm/module.h

## Purpose
Extends the generic module loader data with x86-specific metadata for ORC unwinding and Indirect Target Selection mitigation pages.

## Important APIs/Data Structures
- `struct its_array` holds an array of ITS pages when `CONFIG_MITIGATION_ITS` is enabled.
- `struct mod_arch_specific` adds optional ORC unwind arrays and the ITS page array to each loaded module.

## Control Flow
- The structure layout is config-dependent: ORC fields exist only with `CONFIG_UNWINDER_ORC`, and ITS fields only with `CONFIG_MITIGATION_ITS`.

## Dependencies
- Builds on `asm-generic/module.h` and consumes `struct orc_entry` from `asm/orc_types.h`.

## Integration Points
- Used by the x86 module loader and unwinder so that loadable modules can participate in ORC stack unwinding and mitigation-page management.

## Risks
- Because module loader code interprets this structure directly, field mismatches across config combinations would break module load/unload or unwind behavior.

## Test/Build Signals
- The key build signals are `CONFIG_UNWINDER_ORC` and `CONFIG_MITIGATION_ITS`.
- Successful module loading with ORC unwinding enabled is the practical validation path.
