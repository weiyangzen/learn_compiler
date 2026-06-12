# Research: sources/linux/arch/x86/kernel/cpu/mce/Makefile

## Purpose
This Makefile defines how the x86 Machine Check Exception subsystem is assembled. It identifies the core objects that are always built and the vendor-, feature-, and debug-specific objects selected by Kconfig.

## Important APIs/data structures
- `obj-y = core.o severity.o genpool.o`: unconditional MCE core.
- Conditional objects:
  - `winchip.o`, `p5.o` under `CONFIG_X86_ANCIENT_MCE`
  - `intel.o` under `CONFIG_X86_MCE_INTEL`
  - `amd.o` under `CONFIG_X86_MCE_AMD`
  - `threshold.o` under `CONFIG_X86_MCE_THRESHOLD`
  - `apei.o` under `CONFIG_ACPI_APEI`
  - `dev-mcelog.o` under `CONFIG_X86_MCELOG_LEGACY`
- Injection composite:
  - `mce-inject-y := inject.o`
  - `obj-$(CONFIG_X86_MCE_INJECT) += mce-inject.o`

## Control flow
At build time, Kbuild always links the common MCE engine (`core`, `severity`, `genpool`). Optional vendor handlers, threshold interrupt support, firmware-first APEI bridging, legacy `/dev/mcelog`, and the injection module are added according to Kconfig. The injection support is wrapped as a composed object `mce-inject.o` built from `inject.o`.

## Dependencies
- Kbuild and the x86 MCE Kconfig symbols listed above.
- Separate vendor backends and optional debugging or firmware subsystems.

## Integration points
- This file is the build-time integration map for the MCE subsystem.
- The selected object set determines which hooks declared in `internal.h` are backed by real implementations versus inline stubs.

## Risks
- Misconfigured Kconfig combinations can remove notifier consumers or vendor handlers and thereby silently reduce observability or recovery capability.
- Because many `internal.h` APIs degrade to stubs when configs are off, missing object inclusion can change behavior without compile errors in callers.

## Test/build signals
- Primary build signal is whether the expected `.o` files are linked for a given configuration.
- Runtime feature availability such as CMCI, threshold sysfs, `/dev/mcelog`, APEI bridging, or injection debugfs depends directly on these object selections.
