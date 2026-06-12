# Research: sources/linux/drivers/infiniband/hw/hfi1/efivar.c

## Purpose

This file reads HFI1-specific EFI variables. It builds PCI-address-based variable names, queries EFI runtime services under the HFI1 GUID, and returns allocated data buffers to callers.

## Important APIs/Data Structures

- `HFI1_EFIVAR_GUID` identifies the EFI vendor namespace for HFI1 variables.
- `EFI_DATA_SIZE` caps the temporary read buffer at 4096 bytes.
- `read_efi_var()` performs the low-level UTF-16 variable lookup and returns allocated data.
- `read_hfi1_efi_var()` builds `<domain>:<bus>:<slot>.<func>-<kind>` names from `dd->pcidev` and tries lowercase then uppercase PCI prefixes.

## Control Flow

- `read_hfi1_efi_var()` formats the PCI prefix, appends the caller-provided kind, and calls `read_efi_var()`.
- `read_efi_var()` verifies EFI get-variable support, allocates a UTF-16 name and temporary buffer, converts ASCII to UTF-16, calls `efi.get_variable()`, maps success/not-found/other status to errno, duplicates the exact returned byte count, and frees temporary storage.
- If the lowercase lookup fails, `read_hfi1_efi_var()` uppercases the PCI prefix and tries again.

## Dependencies

- Linux EFI runtime service APIs and EFI status types.
- PCI bus/domain helpers and `dd->pcidev` from HFI1 device data.
- `string_upper()` from Linux string helpers.
- Public declaration in `efivar.h`.

## Integration Points

- Platform or firmware configuration code can use this reader before falling back to EPROM-backed configuration.
- Variable naming ties firmware-provided data to the exact PCI function of an HFI1 device.

## Risks

- EFI runtime access may be unsupported or unavailable after boot, returning `-EOPNOTSUPP`.
- Non-success statuses other than not found collapse to `-EINVAL`, which may obscure detailed EFI failure reasons.
- The function assumes ASCII variable names and a maximum expected size of 4096 bytes.
- Callers own the returned allocation and must free it.

## Test/Build Signals

- Build signal requires EFI and PCI helper symbols to be available in the target kernel configuration.
- Runtime signals include successful reads of expected `<PCI>-<kind>` EFI variables and correct fallback to uppercase PCI prefixes.
- Failure paths should reliably return `*size = 0` and `*return_data = NULL`.
