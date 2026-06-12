# Research: sources/linux/drivers/acpi/acpi_ffh.c

## Purpose
This file installs the ACPI Fixed Function Hardware (FFH) OperationRegion handler. It is a generic wrapper that delegates architecture-specific setup and access logic to weak hooks.

## Important APIs/Data Structures
`static struct acpi_ffh_info ffh_ctx` is the handler context passed to ACPI core. The architecture extension points are `acpi_ffh_address_space_arch_setup()` and `acpi_ffh_address_space_arch_handler()`, both defined here as weak stubs returning `-EOPNOTSUPP`. The ACPI-visible wrapper callbacks are `acpi_ffh_address_space_setup()` and `acpi_ffh_address_space_handler()`.

## Control Flow
`acpi_init_ffh()` calls `acpi_install_address_space_handler()` on `ACPI_ROOT_OBJECT` for `ACPI_ADR_SPACE_FIXED_HARDWARE`. When AML accesses an FFH OpRegion, ACPI core invokes the setup callback once per region and the handler callback per access; both are forwarded directly to the architecture hooks.

## Dependencies
The file depends on ACPI address-space handler registration and on some architecture-specific object file overriding the weak hooks with real FFH semantics.

## Integration Points
Its main integration point is AML OperationRegion evaluation. Architectures that support FFH provide non-weak implementations of the arch hooks and thereby supply the actual behavior.

## Risks
Without an overriding arch implementation, FFH accesses remain unsupported even though the handler installs successfully, so runtime behavior depends on link-time override availability. The wrapper ignores most arguments except the ACPI value and region context, leaving policy entirely to architecture code.

## Test/Build Signals
Build is gated by `CONFIG_ACPI_FFH` and wired through `acpi-$(CONFIG_ACPI_FFH) += acpi_ffh.o`. Runtime verification is that handler installation succeeds and architecture overrides are present on platforms expected to use FFH OpRegions.
