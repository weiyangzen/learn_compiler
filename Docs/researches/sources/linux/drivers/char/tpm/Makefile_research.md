# Research: sources/linux/drivers/char/tpm/Makefile
## Purpose
This Makefile assembles the TPM core module and conditionally adds protocol, eventlog, sysfs, resource-manager, and transport-specific objects. It is the concrete build-time mapping from Kconfig symbols to compilation units.

## Important APIs/Data Structures
- `obj-$(CONFIG_TCG_TPM) += tpm.o` defines the aggregate core TPM module.
- `tpm-y := ...` lists the always-linked core objects, including `tpm-chip.o`, `tpm-interface.o`, `tpm1-cmd.o`, `tpm2-cmd.o`, `tpm2-space.o`, `tpm-sysfs.o`, `eventlog/*.o`, and `tpm2-sessions.o`.
- Conditional append lines such as `tpm-$(CONFIG_ACPI) += tpm_ppi.o eventlog/acpi.o` decide which optional sources are folded into `tpm.o`.
- Backend modules such as `tpm_crb.o`, `tpm_atmel.o`, and the `st33zp24/` subdirectory are exposed through `obj-$()` rules.

## Control Flow
Kbuild first decides whether `tpm.o` exists at all through `CONFIG_TCG_TPM`. If it does, the file appends a fixed set of core objects and then conditionally adds feature-specific objects based on ACPI, EFI, OF, and individual transport driver selections. Separate `obj-$()` entries compile standalone backend modules or subdirectory outputs and link them alongside the core.

## Dependencies
- Depends on Kbuild semantics and on the config symbols declared in this directory's Kconfig files.
- Encodes dependencies on the eventlog subdirectory and on the `st33zp24` subdirectory by referencing those paths directly.
- Assumes symbol/implementation alignment: every object listed here must export the functions expected by the rest of the subsystem.

## Integration Points
- Integrates all listed source files into either the monolithic `tpm` module or dedicated backend modules.
- The `tpm-y` list shows which files form the shared core used by all TPM implementations in this subset.
- The `obj-$(CONFIG_TCG_TIS_ST33ZP24) += st33zp24/` rule links the ST33ZP24 shared core through the nested Makefile.

## Risks
- A stale object list can silently omit code even when Kconfig enables a feature.
- Incorrect grouping between `tpm-y` and standalone `obj-$()` entries can create duplicate symbol or missing symbol failures.
- Since `tpm2-sessions.o` is always part of `tpm.o`, compile-time gating inside source code must remain correct for `CONFIG_TCG_TPM2_HMAC` off cases.

## Test/Build Signals
- The strongest build signal is whether `make` can resolve every object and symbol named here for a chosen config.
- ACPI, EFI, and OF optional object lists act as compile-time smoke tests for the eventlog readers.
- Subdirectory inclusion of `st33zp24/` confirms that nested Kbuild wiring is part of the expected build graph.
