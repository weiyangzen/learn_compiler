# Research: sources/linux/drivers/power/supply/tps65090-charger.c

## Purpose
This platform driver exposes the TI TPS65090 charger as a mains power supply and enables/configures charging when AC input is detected.

## Important APIs and Data Structures
- `struct tps65090_charger` stores device pointers, AC state, IRQ/polling state, passive-mode flag, `power_supply`, and TPS65090 platform data.
- `tps65090_charger_desc` exposes a `tps65090-ac` mains supply with `POWER_SUPPLY_PROP_ONLINE`.
- Register bits include `TPS65090_CHARGER_ENABLE`, `TPS65090_VACG`, and `TPS65090_NOITERM`.
- Device-tree parsing recognizes `ti,enable-low-current-chrg` into `struct tps65090_platform_data`.

## Control Flow
Probe retrieves platform data or parses DT, registers the power supply, configures low-current mode and VACG interrupts unless passive, reads initial charger status, enables charging if present, and either requests a threaded IRQ or starts a polling kthread. The IRQ/polling handler reads charger status and interrupt status, enables charging on VACG, updates `ac_online`, clears interrupts in active mode, and notifies the power-supply core when state changes. Remove stops the polling task if no IRQ was available.

## Dependencies
The driver depends on the TPS65090 MFD register accessors (`tps65090_read()` and `tps65090_write()`), platform-device resources, optional device-tree properties, kthreads/freezer support for polling, and the power-supply core.

## Integration Points
It binds through the platform driver name `tps65090-charger` and OF compatible `ti,tps65090-charger`. `power_supply_config` forwards platform `supplied_to` relationships and firmware node information. Charger state is surfaced as `tps65090-ac/online`.

## Risks
When no IRQ exists, `passive_mode` is set after configuration, so polling avoids writes but initial setup still attempts active configuration. The IRQ handler reads `TPS65090_REG_CG_STATUS1` but bases presence primarily on interrupt status, so unusual interrupt-latch behavior may affect online reporting. `prev_ac_online` is updated only by property reads, so notification behavior depends on both IRQ path and consumer reads.

## Test and Build Signals
Build requires the TPS65090 MFD definitions and power-supply support. Runtime tests should cover IRQ and polling modes, AC insert/remove, low-current DT configuration, charging enable writes, and kthread shutdown on remove.
