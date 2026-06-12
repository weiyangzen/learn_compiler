# Research: sources/linux/include/pcmcia/device_id.h

## Purpose
This header provides initializer macros for PCMCIA device ID tables. The macros fill `struct pcmcia_device_id` match flags, manufacturer/card IDs, function IDs, product-string hashes, multifunction-function numbers, pseudo-function numbers, and optional CIS override filenames.

## Important APIs/Data Structures
- `PCMCIA_DEVICE_MANF_CARD()`, `PCMCIA_DEVICE_FUNC_ID()`, and `PCMCIA_DEVICE_PROD_ID*()` macros match by manufacturer/card, function, or product string hashes.
- Combined macros such as `PCMCIA_DEVICE_MANF_CARD_PROD_ID1()` and product ID combinations set multiple match flags.
- `PCMCIA_MFC_DEVICE_*` and `PCMCIA_PFC_DEVICE_*` add multifunction or pseudo-function matching.
- `PCMCIA_DEVICE_CIS_*` variants include a `.cisfile` override.
- `PCMCIA_DEVICE_NULL` terminates tables.

## Control Flow
Driver source files build static PCMCIA ID arrays using these macros. The PCMCIA core compares parsed CIS/device information against each table entry's `match_flags` and associated fields, then binds the first compatible driver entry. CIS override variants direct the core to use a named CIS file for problematic cards.

## Dependencies
The header depends on `linux/mod_devicetable.h` for `struct pcmcia_device_id` and match-flag definitions. Product string matching relies on precomputed hash values passed by drivers.

## Integration Points
It integrates with PCMCIA module alias generation, driver probe matching, CIS parsing, multifunction card support, and legacy-card quirk handling.

## Risks
Macros silently encode match policy; choosing a broad product-only match can bind unintended cards. Product hash arguments must match the actual CIS strings. Multifunction and pseudo-function numbers must be correct or drivers may attach to the wrong function. CIS override filenames are string constants and require matching firmware/CIS-file availability.

## Test/Build Signals
Build signal is compilation of driver ID tables and module aliases. Runtime tests should probe cards covering MANF/CARD, FUNC_ID, product hashes, multifunction entries, pseudo-function entries, CIS override entries, and null table termination.
