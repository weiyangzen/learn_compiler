# Research: sources/linux/fs/nls/nls_iso8859-5.c

## Purpose
This file implements ISO 8859-5 Cyrillic conversion as a single-byte NLS module.

## Important APIs/Data Structures
Key tables are `charset2uni[256]`, reverse pages `page00`, `page04`, and `page21`, `page_uni2charset[256]`, `charset2lower`, `charset2upper`, and the `nls_table` registered as `iso8859-5`.

## Control Flow
`uni2char` maps Unicode page/offset pairs to one charset byte after verifying output space. `char2uni` maps one input byte to Unicode through `charset2uni`. The module lifecycle uses direct registration and unregistration.

## Dependencies
The code depends on the NLS framework, module support, errno values, and the generated Cyrillic/punctuation mapping tables.

## Integration Points
Filesystems load `iso8859-5` through the NLS registry. The table supplies Cyrillic-aware byte case maps to consumers that do charset-level folding.

## Risks
The module only covers ISO 8859-5 Cyrillic, not KOI8 or Windows Cyrillic encodings. Misconfiguration can produce valid but wrong Unicode. Reverse page 21 covers selected punctuation only, so broad Unicode punctuation is not supported.

## Test/Build Signals
Tests should include Cyrillic upper/lower pairs from page 04, selected page 21 punctuation, unmappable Unicode, output buffer exhaustion, and successful register/unregister flow.
