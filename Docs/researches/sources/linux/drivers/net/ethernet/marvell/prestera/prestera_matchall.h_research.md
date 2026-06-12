# Research: sources/linux/drivers/net/ethernet/marvell/prestera/prestera_matchall.h

## Purpose

This header declares the Prestera TC matchall offload interface. It is used by the flow-block dispatcher and by flower code that needs matchall priority bounds.

## Important APIs and Data Structures

- `prestera_mall_replace()` installs or replaces a supported matchall offload.
- `prestera_mall_destroy()` removes matchall state from a flow block.
- `prestera_mall_prio_get()` returns matchall min/max priority for conflict checks.

## Control Flow

`prestera_flow.c` calls replace/destroy for `TC_SETUP_CLSMATCHALL` commands. `prestera_flower.c` calls the priority getter before adding flower filters to enforce supported hardware ordering.

## Dependencies

The header includes `<net/pkt_cls.h>` for `struct tc_cls_matchall_offload` and forward declares `struct prestera_flow_block`.

## Integration Points

- Flow-block command dispatch in `prestera_flow.c`.
- Flower priority validation in `prestera_flower.c`.
- SPAN/mirroring implementation in `prestera_matchall.c`.

## Risks

- The interface is block-scoped rather than cookie-scoped, matching the implementation's single matchall state model.
- Callers must interpret `-ENOENT` from `prestera_mall_prio_get()` as "no matchall installed" rather than a hard failure.

## Test and Build Signals

- Build signal is successful inclusion by flow and flower implementation files.
- Runtime signal is that TC matchall commands are dispatched through this interface and that flower priority checks see matchall state.
