# Research: sources/linux/security/integrity/platform_certs/efi_parser.c
## Purpose
This file parses EFI signature list blobs and dispatches each supported signature element to a caller-provided handler.

## Important APIs/Data Structures
- `parse_efi_signature_list()` is the only exported API in this file.
- It consumes `efi_signature_list_t` sublists and `efi_signature_data_t` elements.
- The caller supplies `get_handler_for_guid()`, which maps a signature type GUID to an element handler.

## Control Flow
The parser walks the input blob sublist by sublist, validates list size, header size, signature size, and element alignment, asks for a handler for the sublist GUID, and either skips the sublist or calls the handler for every element. It returns `-EBADMSG` for malformed structure and `0` for a structurally valid parse.

## Dependencies
The file depends on EFI type definitions and kernel logging. It intentionally does not know keyring or blacklist policy; those decisions come from handler lookup functions in `keyring_handler.c`.

## Integration Points
UEFI, powerpc secure variable, and other platform certificate loaders call this parser for db, dbx, MOK, trusted CA, and module-signing databases.

## Risks
Size validation is security-critical because firmware-provided blobs are external input. Handler callbacks cannot return errors, so per-element load failures are logged by handlers but do not fail parsing. Pointer arithmetic over `void *` relies on kernel C extensions.

## Test/Build Signals
Good signals include successful parsing of mixed EFI signature lists, graceful skipping of unsupported GUIDs, and `-EBADMSG` for truncated, overrun, undersized, or misaligned lists.
