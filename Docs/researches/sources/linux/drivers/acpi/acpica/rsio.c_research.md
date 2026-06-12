# Research: sources/linux/drivers/acpi/acpica/rsio.c

## Purpose
`rsio.c` defines conversion-table scripts for classic I/O-oriented resource descriptors: `IO`, `FixedIO`, `GenericRegister`, `EndDependent`, `EndTag`, and `StartDependent` descriptors.

## Important APIs/Data Structures
- `acpi_rs_convert_io`, `acpi_rs_convert_fixed_io`, `acpi_rs_convert_generic_reg`, `acpi_rs_convert_end_dpf`, `acpi_rs_convert_end_tag`: bidirectional `struct acpi_rsconvert_info` tables.
- `acpi_rs_get_start_dpf` and `acpi_rs_set_start_dpf`: specialized tables for the variable-length `StartDependentFunctions` descriptor.
- Uses conversion opcodes such as `ACPI_RSC_MOVE8/16/64`, `ACPI_RSC_1BITFLAG`, `ACPI_RSC_LENGTH`, and `ACPI_RSC_EXIT_*`.

## Control Flow
- The file itself is declarative; `rsmisc.c` interprets each table.
- `acpi_rs_get_start_dpf` sets default compatibility/performance values, reads the descriptor length bit, and exits early if the optional flag byte is absent.
- `acpi_rs_set_start_dpf` starts with a 1-byte-flags form, then conditionally shrinks to the shorter no-priority descriptor when both priority fields match acceptable defaults or when the caller explicitly requested the compact form.
- The remaining descriptors are straightforward field-copy/flag-copy mappings.

## Dependencies
- Consumed by `rsinfo.c` dispatch arrays.
- Executed by generic converters in `rsmisc.c`.
- Struct layouts and AML offsets come from `acresrc.h`.

## Integration Points
- `rslist.c` uses these tables when decoding AML streams or serializing internal lists.
- `rscalc.c` depends on descriptor-length conventions captured here, especially the optional-byte optimization for `IRQ`/`StartDependent` families.
- `rsdumpinfo.c` contains matching debug metadata for these resource layouts.

## Risks
- The start-dependent optimization logic is compact but subtle; wrong defaults or exit conditions would emit the wrong descriptor form.
- Because this file is table-only, semantic constraints beyond packing/unpacking are mostly not enforced here.
- Any struct layout drift requires offset table updates.

## Test/Build Signals
- Built under `ACPI_RESOURCES` with no compile guards.
- No direct tests are embedded; round-trip conversion of `IO`, `FixedIO`, `GenericRegister`, and start/end dependent descriptors is the main validation path.
