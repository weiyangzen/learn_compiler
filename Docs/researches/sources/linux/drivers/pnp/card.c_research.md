# Research: sources/linux/drivers/pnp/card.c

## Purpose
This file manages PNP cards, which are groups of related PNP logical devices, and provides the card-driver API used by drivers that need to bind to a multi-device card.

## Important APIs/data structures
- Global lists `pnp_cards` and `pnp_card_drivers` track cards and card drivers.
- `match_card()` matches a card ID plus required child device IDs against a `pnp_card_driver` ID table.
- `struct pnp_card_link` is allocated during successful card-driver probe and tracks driver/card association and PM state.
- Public APIs include `pnp_alloc_card()`, `pnp_add_card()`, `pnp_add_card_device()`, `pnp_request_card_device()`, `pnp_release_card_device()`, `pnp_register_card_driver()`, and `pnp_unregister_card_driver()`.

## Control flow
Protocol backends allocate a card, add logical devices to it, and call `pnp_add_card()`. Card registration creates card sysfs attributes, links the card into global/protocol lists, registers all child devices, and probes already-registered card drivers. A card driver registers by wrapping itself in a normal PNP driver with auto-matching disabled, joining `pnp_card_drivers`, and probing existing cards. `pnp_request_card_device()` binds an individual child device to the card driver by forcing the PNP bus probe and binding path.

## Dependencies
The file depends on the PNP core bus, public PNP card-driver structures, global `pnp_lock`, DMA mask helpers, and the device model.

## Integration points
ISA PnP uses card grouping heavily, and card drivers use the exported request/release helpers to claim child logical devices. Sysfs attributes expose card name and card IDs. Suspend/resume wrappers call card-driver callbacks through the linked child device.

## Risks
Manual binding in `pnp_request_card_device()` directly manipulates `dev->dev.driver` and relies on PNP bus probe semantics; errors must clear `card_link` and driver pointers. `pnp_interface_attach_card()` failures are ignored by `pnp_add_card()`, so sysfs attribute creation errors do not stop registration. Card-driver remove callback swapping is subtle and can mis-handle teardown if changed carelessly.

## Test/build signals
Build should export the card-driver symbols. Runtime signals include card sysfs `name` and `card_id` files, successful card-driver probe only when all required child IDs exist, and clean release of requested child devices during driver removal.
