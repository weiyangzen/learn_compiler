# Research: sources/linux/drivers/comedi/drivers/ni_routing/ni_device_routes.h

## Purpose

`ni_device_routes.h` is the thin bridge between the general NI routing API and the generated board-route registry. Its job is to expose the registry symbol and pull in the shared route-table type definitions from `../ni_routes.h`.

## Important APIs/data structures

- The file reuses `struct ni_device_routes` from `../ni_routes.h`; it does not define any new structures.
- `extern struct ni_device_routes *const ni_device_routes_list[];` is the single exported declaration.
- The include guard `_COMEDI_DRIVERS_NI_ROUTINT_NI_DEVICE_ROUTES_H` prevents duplicate inclusion, although the macro name contains the apparent typo `ROUTINT` rather than `ROUTING`.

## Control flow

There is no executable control flow here. The header’s practical flow is inclusion-based: code that wants the generated registry includes this header, gains the shared route-table definitions via `../ni_routes.h`, and can then reference the sentinel-terminated `ni_device_routes_list`.

The comment `"This file is meant to be included by comedi/drivers/ni_routes.c"` is an integration hint that narrows intended consumers even though the declaration is generic enough for other internal routing code to use.

## Dependencies

- `../ni_routes.h` for the route-structure and API declarations.
- The companion implementation file `ni_device_routes.c`, which provides the declared registry symbol.

## Integration points

- This header is the public face of the generated registry for the NI routing implementation layer.
- It lets routing lookup code depend on one stable declaration rather than including the much larger board aggregate header directly.
- Per-board files do not include this header; they include `../ni_device_routes.h` instead, so this file mainly serves lookup/registry consumers rather than generators.

## Risks

- The typo in the include-guard name is harmless if consistent, but it increases maintenance risk because future edits could accidentally introduce a second, differently spelled guard.
- The header comment references a single intended includer, so spreading use of this header more widely could create tighter coupling to the generated registry than originally intended.
- Because the registry is declared as an array of pointers, consumers must respect the sentinel protocol; there is no declared count to protect against overrun if iteration code is wrong.

## Test/build signals

- Successful compilation depends on `../ni_routes.h` staying self-contained enough for this bridge header to include it directly.
- Link-time resolution of `ni_device_routes_list` is the primary build signal; if the generated registry object is missing, users of this header fail fast.
- The file’s simplicity means verification is mostly structural: include-guard correctness, declaration/definition agreement, and successful inclusion from the intended routing implementation units.
