# Research: sources/linux/drivers/regulator/stpmic1_regulator.c

## Purpose
This file implements the regulator driver for STPMIC1 PMIC regulators. It exposes four bucks, six LDOs, DDR reference, boost, and two power-switch outputs, with over-current protection, mode control, pull-down, bypass, active discharge, reset-mask, and IRQ notification support where applicable.

## Important APIs and Data Structures
`struct stpmic1_regulator_cfg` wraps a regulator descriptor with mask-reset and over-current control register metadata. Static linear ranges define the supported voltages for buck and LDO rails. Multiple ops tables model rail capabilities: bucks support mode and pull-down, LDO3 supports bypass, fixed rails expose enable-only operations, and switches support active discharge. `stpmic1_regulator_cfgs` is the authoritative descriptor/config table; `stpmic1_matches` maps OF child names to descriptors.

## Control Flow
`stpmic1_regulator_probe()` matches child regulator nodes with `of_regulator_match()`, then calls `stpmic1_regulator_register()` for every configured rail. Registration fills config with parent PMIC regmap and OF/init data, registers the descriptor, optionally sets the `st,mask-reset` bit, and requests an over-current IRQ if the child node provides one. Mode operations read or update buck low-power mode bits. `stpmic1_set_icc()` only supports enabling protective over-current shutdown with default limits and severity. The IRQ handler sends `REGULATOR_EVENT_OVER_CURRENT`.

## Dependencies
The driver depends on the STPMIC1 MFD core, DT bindings in `dt-bindings/mfd/st,stpmic1.h`, regmap, OF IRQs, platform devices, and the regulator framework. The parent MFD supplies `struct stpmic1` and its regmap.

## Integration Points
Device-tree integration uses a node compatible with `st,stpmic1-regulators` containing children named `buck1`, `ldo3`, `boost`, `pwr_sw1`, and similar. Consumers interact through standard regulator APIs; board policy can request `st,mask-reset`, over-current IRQs, regulator modes, bypass for LDO3, and active discharge for switches.

## Risks
The probe registers every descriptor even if a matching OF node is absent, relying on match data that may have null init data or OF node fields. `stpmic1_get_mode()` ignores `regmap_read()` errors. Over-current configuration intentionally rejects custom limits, warnings, and disable requests. IRQ setup is per child node and depends on correct interrupt wiring in DT.

## Test and Build Signals
Build should compile with STPMIC1 MFD bindings, OF IRQ, regmap, and regulator support. Runtime validation should check all 14 regulators, voltage mapping for each range table, buck normal/standby mode transitions, LDO3 bypass, switch active discharge, pull-down programming, `st,mask-reset` writes, over-current protection enable, and IRQ notification delivery.
