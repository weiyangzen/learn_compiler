# Research: sources/linux/drivers/usb/chipidea/ci.h

## Purpose
`ci.h` is the shared internal header for the ChipIdea HDRC driver. It defines register indices, endpoint and controller state structures, role abstractions, inline role/register helpers, and prototypes shared by core, host, gadget, OTG, debug, and platform glue code.

## Important APIs/Data Structures
Key structures are `struct ci_hw_ep`, `struct ci_role_driver`, `struct hw_bank`, and `struct ci_hdrc`. `struct ci_hdrc` holds the device, lock, register bank, IRQ, role driver array, OTG FSM state, USB role switch, workqueue, DMA pools, gadget fields, endpoints, PHYs, HCD pointer, extcon event flags, platform data, PM flags, revision, and role-switch mutex. Inline APIs include `ci_role_start`, `ci_role_stop`, `ci_role_to_usb_role`, `usb_role_to_ci_role`, `hw_read`, `hw_write`, `hw_test_and_clear`, and `ci_otg_is_fsm_mode`.

## Control Flow
The role helpers start and stop host/gadget implementations and update legacy USB PHY events. Register helpers abstract masked IO access to the precomputed register map. `ci_otg_is_fsm_mode` gates OTG FSM behavior on hardware dual-role capability, available role drivers, and OTG capability flags.

## Dependencies
The header depends on Linux USB gadget, OTG, role switch, ULPI, IRQ, list, and PHY-related types. It expects platform data from `<linux/usb/chipidea.h>` and bit masks from companion headers in implementation files.

## Integration Points
Every ChipIdea implementation file in this group includes `ci.h`. Platform glue indirectly depends on exported core APIs declared elsewhere but uses `struct ci_hdrc_platform_data` fields that the core stores in `ci->platdata`.

## Risks
Because inline helpers perform IO and role transitions, changes here affect all objects. `ci_role_start` does not take the role mutex itself; callers must serialize role changes. The i.MX28 write workaround emits architecture-specific `swp` only under `CONFIG_SOC_IMX28`, so flag/config mismatches can break writes on affected hardware.

## Test/Build Signals
Build coverage across all ChipIdea objects is the main signal. Runtime signals include stable role transitions, correct register reads/writes after LPM layout detection, and proper OTG FSM gating when `CONFIG_USB_OTG_FSM` is enabled or disabled.
