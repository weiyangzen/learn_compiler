# Research: sources/linux/security/apparmor/include/secid.h

## Purpose
This header declares AppArmor security identifier allocation and conversion APIs. Secids provide numeric handles for labels and allow LSM/audit/network code to translate between secids and security contexts.

## Important APIs/data structures
`AA_SECID_INVALID` is never allocated, and `AA_SECID_WILDCARD` matches any secid. `apparmor_display_secid_mode` controls whether mode is displayed when converting secids to security contexts. APIs include `aa_secid_to_label()`, `apparmor_secid_to_secctx()`, `apparmor_lsmprop_to_secctx()`, `apparmor_secctx_to_secid()`, `apparmor_release_secctx()`, `aa_alloc_secid()`, and `aa_free_secid()`.

## Control flow
Labels receive secids through `aa_alloc_secid()`, expose them to LSM consumers, and release them with `aa_free_secid()` during label destruction. Conversion APIs map numeric secids or LSM properties to printable contexts and parse contexts back to secids.

## Dependencies
It includes Linux slab and types headers and references `aa_label`, `lsm_context`, and `lsm_prop`.

## Integration points
`label.c` allocates secids during label initialization and frees them in label destruction. `lsm.c` registers secctx conversion hooks to these AppArmor functions. Network secmark rules in `net.h` store secids.

## Risks
Secid-to-label mappings pin or reference labels, so allocation/free must match label lifetime exactly. Wildcard and invalid values must never be confused with real labels. Context formatting must respect namespace and mode display settings.

## Test/build signals
Runtime signals include stable secid allocation for labels, correct `secid_to_secctx`/`secctx_to_secid` conversions, and proper secmark matching against stored secids. Build signals include LSM hook registration compiling with these prototypes.
