# Research: sources/linux/drivers/pnp/isapnp/compat.c

## Purpose
This file provides legacy ISA PnP compatibility helpers for drivers still using old vendor/function ID APIs instead of newer PNP matching.

## Important APIs/data structures
- `pnp_convert_id()` converts 16-bit ISA PnP vendor and device/function values into a 7-character EISA-style PNP ID string.
- `pnp_find_dev()` searches either all global PNP devices or devices under a given card for a matching converted ID.
- The exported symbol is `pnp_find_dev()`.

## Control flow
`pnp_find_dev()` converts the requested ID and the special any-ID value, then iterates from the supplied `from` device or from the start of the relevant list. With no card it walks `pnp_global`; with a card it walks `card->devices`. It returns the first device whose ID list matches.

## Dependencies
The file depends on public ISA PnP definitions from `<linux/isapnp.h>`, PNP lists from the core, and `compare_pnp_id()` from `driver.c`.

## Integration points
Legacy ISA PnP drivers call `pnp_find_dev()` to locate logical devices without registering as normal PNP drivers. The helper bridges old vendor/function IDs to the PNP core's string ID model.

## Risks
The global-list search treats the all-any converted ID specially; misuse can return broad matches. Callers receive raw device pointers without extra lifetime management in this helper, so they must follow legacy expectations carefully.

## Test/build signals
Build signal is an exported `pnp_find_dev` symbol in ISA PnP builds. Runtime behavior can be checked by locating known ISA PnP devices by vendor/function and by iterating with the `from` argument.
