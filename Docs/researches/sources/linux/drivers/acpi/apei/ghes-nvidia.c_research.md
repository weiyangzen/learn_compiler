# Research: sources/linux/drivers/acpi/apei/ghes-nvidia.c

## Purpose
This file is a vendor GHES consumer for NVIDIA-specific CPER sections. It registers a notifier with GHES vendor-record dispatch, recognizes one NVIDIA GUID, validates the section payload length, and prints the vendor-defined register dump.

## Important APIs/data structures
- `struct cper_sec_nvidia` describes the variable-length NVIDIA CPER payload, including a counted register array.
- `nvidia_ghes_notify()` is the notifier callback registered with GHES.
- `nvidia_ghes_print_error()` formats the decoded payload to the device log.
- The driver binds through ACPI HID `NVDA2012`.

## Control flow
- Platform probe allocates `struct nvidia_ghes_private`, initializes the notifier block, and registers it with `devm_ghes_register_vendor_record_notifier()`.
- On each vendor-record notification, the callback imports the section GUID, ignores non-NVIDIA sections, validates the minimum payload size, logs severity/size, and prints fixed plus variable register data.
- The register walk uses `struct_size()` to ensure the counted trailing array fits inside the reported section length.

## Dependencies
- Depends on GHES vendor notifier exports from `ghes.c`, ACPI CPER helpers, and standard platform-driver infrastructure.

## Integration points
- Extends generic GHES handling instead of replacing it; the core GHES code still owns record acquisition and dispatch.
- Uses devm registration, so notifier teardown follows device lifetime automatically.

## Risks
- The main risk is firmware emitting a truncated or inconsistent NVIDIA payload; the driver mitigates this with explicit size checks.
- The implementation is logging-only, so it does not attempt recovery or state changes based on the vendor record.

## Test/build signals
- Successful binding is implied by probe success for ACPI HID `NVDA2012`.
- Runtime evidence comes from device log lines showing `NVIDIA CPER section` plus decoded fields and register pairs.
