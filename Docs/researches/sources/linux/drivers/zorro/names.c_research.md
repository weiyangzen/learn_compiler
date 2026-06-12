# Research: sources/linux/drivers/zorro/names.c

## Purpose
Builds init-only Zorro manufacturer/product lookup tables and assigns readable names to detected devices.

## Important APIs/data structures
Important data structures are `struct zorro_prod_info`, `struct zorro_manuf_info`, generated arrays from `devlist.h`, and `zorro_name_device`. Macros `MANUF`, `PRODUCT`, and `ENDMANUF` are redefined multiple times to create strings, product arrays, and manufacturer tables.

## Control flow
At init, `zorro_name_device` searches `zorro_manuf_list` for the manufacturer ID, then searches the manufacturer product array using product plus extended product code. A manufacturer-only match formats `Zorro device <id> (<manufacturer>)`; a full match formats manufacturer plus product and appends an instance number for duplicates.

## Dependencies
Depends on generated `devlist.h`, Zorro ID extraction macros from `linux/zorro.h`, and initdata lifetime because names are needed only while probing.

## Integration points
Called from `zorro.c` during AutoConfig device enumeration to replace default numeric device names before resources and devices are registered.

## Risks
The generated tables live in init memory, so names must be copied into `dev->name` during initialization. Duplicate tracking mutates `seen`; incorrect generated IDs would produce misleading names.

## Test/build signals
Build signal is `CONFIG_ZORRO_NAMES` plus successful `devlist.h` generation. Runtime signal is descriptive Zorro device/resource names during boot.
