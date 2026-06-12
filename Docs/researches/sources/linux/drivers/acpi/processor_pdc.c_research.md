# Research: sources/linux/drivers/acpi/processor_pdc.c

## Purpose
This file implements `_PDC` negotiation for processor objects. It advertises OS processor capability bits to firmware so BIOS and OSPM agree on which ACPI processor features may be used.

## Important APIs/Data Structures
- `acpi_set_pdc_bits()` fills the three-word `_PDC` input buffer and delegates architecture-specific bit selection to `arch_acpi_set_proc_cap_bits()`.
- `acpi_processor_alloc_pdc()` allocates the `struct acpi_object_list`, embedded `union acpi_object`, and the backing 12-byte buffer.
- `acpi_processor_eval_pdc()` evaluates `_PDC`.
- `acpi_processor_set_pdc()` is the public per-handle helper.
- `acpi_early_processor_set_pdc()` walks processor namespace objects and processor devices during boot.

## Control Flow
- `acpi_processor_set_pdc()` first checks `arch_has_acpi_pdc()`, then allocates the buffer, evaluates `_PDC`, and frees all temporary allocations.
- `acpi_early_processor_set_pdc()` first runs `acpi_proc_quirk_mwait_check()`, then walks both `ACPI_TYPE_PROCESSOR` objects and `ACPI_PROCESSOR_DEVICE_HID` devices, skipping handles that are not physically present.

## Dependencies
- Depends on architecture hooks for capability selection and on `processor_physically_present()` from the local ACPI processor code.
- Uses AML method evaluation and namespace walking from the ACPI core.

## Integration Points
- Early `_PDC` setup is part of processor feature handshake before later idle/performance logic trusts firmware interfaces.
- Architecture hooks make this file a generic front-end for x86 or other per-arch processor capability advertisement.

## Risks
- The buffer shape is fixed at 12 bytes; if firmware or architecture expectations diverge, negotiation silently degrades to legacy behavior.
- Failures are mostly logged at debug/error level and then tolerated, so broken firmware may fall back without strong user-visible diagnosis.

## Test/Build Signals
- `acpi_early_processor_set_pdc()` is `__init`, indicating boot-time use.
- Successful behavior depends on the platform implementing `_PDC`; platforms without it should still boot via the legacy path.
- The code exercises both namespace-walk and `acpi_get_devices()` enumeration paths, so either object model should be covered by tests.
