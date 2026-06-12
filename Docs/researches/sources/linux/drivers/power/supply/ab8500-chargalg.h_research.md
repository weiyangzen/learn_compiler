# Research: sources/linux/drivers/power/supply/ab8500-chargalg.h

## Purpose

This header defines the small charger abstraction consumed by the AB8500 charging algorithm. It lets the charge algorithm interact uniformly with AC and USB charger power supplies through `ux500_charger` operations stored as power-supply driver data.

## Important APIs/Data Structures

- `psy_to_ux500_charger(x)` maps a power-supply pointer to `power_supply_get_drvdata(x)`. The comment states this is valid only for `POWER_SUPPLY_TYPE_MAINS` and `POWER_SUPPLY_TYPE_USB` supplies that use `struct ux500_charger` as their driver data.
- `struct ux500_charger_ops` provides operation pointers for `enable`, `check_enable`, `kick_wd`, and `update_curr`.
- `struct ux500_charger` stores the backing `power_supply`, operation table, maximum output voltage/current, watchdog refresh value, and enabled state.

## Control Flow

The header has no standalone control flow. It defines the callbacks that `ab8500_chargalg.c` invokes when state-machine transitions require enabling a charger, checking whether hardware remains enabled, kicking the watchdog, or updating current during maximization and protection logic.

## Dependencies

The header depends on `<linux/power_supply.h>` and on external charger implementations that register AC or USB power supplies with `struct ux500_charger` as their driver data. The AB8500 charge algorithm depends on this contract when discovering chargers through `power_supply_for_each_psy()`.

## Integration Points

`ab8500_chargalg.c` includes this header, discovers `POWER_SUPPLY_TYPE_MAINS` and `POWER_SUPPLY_TYPE_USB` supplies, converts them with `psy_to_ux500_charger()`, and calls their ops from its state machine. The abstraction is also a contract for AB8500 charger implementations built with the same battery-management group.

## Risks

The macro is a raw cast by convention: if a mains or USB supply in the scanned graph does not use `struct ux500_charger` as driver data, the charge algorithm can dereference the wrong structure. The operation pointers are optional in practice, so call sites must check for null callbacks and handle `-ENXIO`. The header itself cannot enforce that max voltage/current units are microvolts and microamps.

## Test/Build Signals

Build validation comes from compiling `ab8500_chargalg.c` and charger implementations against this header. Runtime validation requires AC/USB power supplies exposing compatible driver data and successful invocation of `enable`, `kick_wd`, `check_enable`, and `update_curr` during normal charging, watchdog refresh, and current maximization.
