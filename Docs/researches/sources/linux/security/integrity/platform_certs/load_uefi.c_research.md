# Research: sources/linux/security/integrity/platform_certs/load_uefi.c
## Purpose
This UEFI loader imports Secure Boot and shim MOK certificate/revocation databases into integrity keyrings and blacklist infrastructure.

## Important APIs/Data Structures
- `load_uefi_certs()` is registered as a `late_initcall`.
- `get_cert_list()` reads EFI variables with a size probe followed by allocation and second read.
- `load_moklist_certs()` loads MOK certificates from the EFI MOKvar config table or `MokListRT` variable.
- `uefi_skip_cert[]` lists Apple T2 systems where db/dbx reads are skipped to avoid firmware crashes.

## Control Flow
The loader first applies the DMI skip quirk and checks runtime get-variable support. It reads db unless `MokIgnoreDB` exists, parses db into the platform keyring, reads dbx into blacklist/revocation handlers, then only if secure boot is enabled reads MokListXRT revocations and MokListRT certificates. MOK config-table data is preferred over the UEFI variable.

## Dependencies
The file depends on EFI runtime services, shim variable GUIDs, DMI matching, architecture secure boot state, EFI signature-list parser, keyring handlers, and integrity keyring APIs.

## Integration Points
It is a main source of platform and MOK trust for integrity appraisal, module signature checks, and revocation enforcement. MOK routing delegates to `get_handler_for_mok()` and therefore machine/platform keyring policy.

## Risks
Firmware variable reads are platform-sensitive, as shown by the T2 skip list. MOK/MOKx trust is intentionally gated by secure boot state. Handler callbacks log import failures but parser success can still be returned for structurally valid databases.

## Test/Build Signals
Signals include correct no-op on systems without EFI get-variable support, db skip when `MokIgnoreDB` is present, db/dbx import on secure boot systems, MOK import only with secure boot, MOKvar table precedence, and DMI skip behavior on listed Apple systems.
