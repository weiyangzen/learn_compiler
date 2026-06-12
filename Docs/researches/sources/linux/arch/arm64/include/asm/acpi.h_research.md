# Research: sources/linux/arch/arm64/include/asm/acpi.h

## Purpose
This header collects arm64-specific ACPI declarations, policies, and helper macros. It defines how arm64 interprets ACPI CPU and idle-state metadata, exposes architecture hooks used by generic ACPI code, and provides configuration-dependent stubs when ACPI features are disabled.

## Important APIs/Data Structures
- MADT validation helpers include `ACPI_MADT_GICC_MIN_LENGTH`, `BAD_MADT_GICC_ENTRY`, `ACPI_MADT_GICC_SPE`, and `ACPI_MADT_GICC_TRBE`.
- Idle-state translation is handled by `arch_get_idle_state_flags`.
- Core hooks include `disable_acpi`, `enable_acpi`, `acpi_cpu_get_madt_gicc`, `get_cpu_for_acpi_id`, `acpi_init_cpus`, and `apei_claim_sea`.
- Parking-protocol, NUMA, and APEI support are conditionally declared with inline stubs when disabled.

## Control Flow
- The file is mostly declarative, but some inline helpers encode policy: `disable_acpi` flips all three ACPI disable flags, `acpi_has_cpu_in_madt` always returns true on arm64, and `acpi_get_enable_method` selects between PSCI and parking protocol.
- Conditional compilation slices the API surface based on `CONFIG_ACPI`, `CONFIG_ARM64_ACPI_PARKING_PROTOCOL`, `CONFIG_ACPI_APEI`, and `CONFIG_ACPI_NUMA`.

## Dependencies
- Includes EFI, memblock, PSCI, cpuidle, and several arm64 platform headers such as `cputype.h`, `io.h`, `smp_plat.h`, and `tlbflush.h`.
- Shared with generic ACPI core and arm64 ACPI implementation files elsewhere in the tree.

## Integration Points
- Provides the arm64 architecture contract consumed by generic ACPI processors, APEI, NUMA, and CPU idle code.
- Links MADT CPU discovery with arm64 CPU mapping and boot enable-method logic.
- Exposes strict-policy decisions such as `acpi_strict = 1`, meaning no out-of-spec workarounds are expected on arm64.

## Risks
- MADT length/offset macros must track ACPI specification evolution carefully; stale offsets would lead to broken table parsing.
- `acpi_get_enable_method` encodes boot-time CPU bring-up policy and therefore affects SMP boot behavior.
- Because many interfaces degrade to stubs when configs are disabled, callers must handle `-ENOSYS` or false returns correctly.

## Test/Build Signals
- Compile-time coverage is broad because many generic ACPI files include this header.
- Runtime signals include correct CPU discovery from MADT, correct idle-state flag mapping, and successful NUMA or parking-protocol bring-up when enabled.
- The stubbed inline functions are also important build signals for non-ACPI configurations.
