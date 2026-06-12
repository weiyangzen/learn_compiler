# Research: sources/linux/certs/revocation_certificates.S

## Purpose
Embeds the generated revocation certificate list into the kernel image and exports start/end-derived size symbols for runtime loading.

## Important APIs/Data Structures
- Symbols `revocation_certificate_list` and `revocation_certificate_list_size`.
- Internal labels `__revocation_list_start` and `__revocation_list_end`.
- `.incbin "certs/x509_revocation_list"` to include the generated DER blob.

## Control Flow
This assembly file places the revocation certificate blob in `__INITRODATA`, aligns the data, emits a global symbol for the blob start, and computes a 32-bit or 64-bit size symbol depending on `CONFIG_64BIT`. Runtime code later reads those symbols directly; there is no active logic inside the assembly itself.

## Dependencies
- Generated binary `certs/x509_revocation_list`.
- Kernel init-section macros from included headers.

## Integration Points
- Consumed by `blacklist.c` to load compiled-in revocation certificates during late init.
- Built only when revocation-list support is selected.

## Risks
- Missing or malformed generated input breaks assembly or later runtime loading.
- The blob is init-only data, so consumers must use it during the intended initialization window.

## Test/Build Signals
- Primarily a link/build artifact.
- Validation comes from successful assembly/linking and from `load_revocation_certificate_list()` loading a nonzero-sized blob at boot.
