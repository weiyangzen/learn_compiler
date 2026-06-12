# Research: sources/linux/arch/arm64/kernel/acpi_parking_protocol.c

## Purpose
- Implements the ARM64 ACPI parking protocol secondary-CPU boot method.

## Important APIs/data structures
- `struct parking_protocol_mailbox` mirrors the firmware mailbox layout and `struct cpu_mailbox_entry` stores the kernel-side metadata.
- `acpi_set_mailbox_entry()` records mailbox address, parking protocol version, and GIC CPU ID from MADT GICC entries.
- `acpi_parking_protocol_valid()` reports whether a CPU has usable mailbox metadata.
- `acpi_parking_protocol_ops` exports `cpu_init`, `cpu_prepare`, `cpu_boot`, and `cpu_postboot` callbacks via `struct cpu_operations`.

## Control flow
- Boot preparation stores per-CPU mailbox metadata. On secondary boot, `acpi_parking_protocol_cpu_boot()` maps the mailbox, verifies firmware left `cpu_id` at `~0U`, writes the physical secondary entry point and GIC CPU ID in little-endian form, then sends a wakeup IPI.
- After the CPU comes online, `cpu_postboot` checks that firmware cleared the mailbox entry point as required by the protocol.

## Dependencies
- Depends on ACPI MADT definitions, MMIO mapping helpers, and the generic ARM64 `cpu_operations` infrastructure.

## Integration points
- Selected by `cpu_ops.c` on ACPI systems whose `enable-method` is the parking protocol.

## Risks
- Mailbox memory type assumptions are explicitly weaker than the protocol's strict recommendation, which is acceptable here but should not be generalized blindly.
- The file relies on firmware using little-endian mailbox values regardless of kernel endianness, so any loader that ignores the comment can fail to boot secondary CPUs.

## Test/build signals
- Build inclusion is gated by `CONFIG_ARM64_ACPI_PARKING_PROTOCOL`.
- Runtime signals are secondary CPU bring-up success and the postboot warning if firmware fails to clear `entry_point`.
