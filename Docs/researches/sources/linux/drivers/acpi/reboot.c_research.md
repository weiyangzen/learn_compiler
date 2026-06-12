# Research: sources/linux/drivers/acpi/reboot.c

## Purpose
This file implements ACPI reboot through the FADT reset register. It provides a small architecture-independent wrapper that interprets the reset register address space and triggers the appropriate reset mechanism.

## Important APIs/Data Structures
- `acpi_reboot()` is the only public entry point.
- `acpi_pci_reboot()` handles the `ACPI_ADR_SPACE_PCI_CONFIG` case when PCI support is enabled.
- The implementation consumes `acpi_gbl_FADT.reset_register`, `reset_value`, `flags`, and FADT revision fields.

## Control Flow
- `acpi_reboot()` exits early if ACPI is disabled, the FADT revision is too old, or the reset-register-supported flag is absent.
- For PCI config-space reset, it locates bus 0, computes the device/function/offset tuple from the generic address, and writes the reset byte.
- For system-memory or system-I/O reset registers, it calls `acpi_reset()`.
- After any write, it delays 15 ms to avoid racing with fallback reboot paths on platforms that reset asynchronously.

## Dependencies
- Depends on global ACPICA FADT state, optional PCI config-space access, and `acpi_reset()`.
- Uses `mdelay()` as a post-write platform workaround.

## Integration Points
- This is called by higher-level reboot logic when ACPI reset is selected as the reboot mechanism.
- PCI versus memory/I/O decoding is intentionally centralized here instead of scattering FADT reset handling across architecture code.

## Risks
- The PCI path assumes the reset register can only target bus 0, following the ACPI expectation; firmware violating that would not reset correctly.
- The code ignores FADT bit-width/offset fields because common firmware and Windows behavior do the same, which is compatibility-friendly but less strict.
- If PCI support is missing and firmware exposes only PCI reset, the function degrades to a warning without alternative recovery here.

## Test/Build Signals
- `CONFIG_PCI` changes behavior from real PCI reset writes to a warning stub.
- Practical verification is platform-dependent and high-impact; build coverage mostly checks that FADT/PCI paths compile.
