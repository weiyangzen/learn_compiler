# Research: sources/linux/drivers/soc/rockchip/io-domain.c

## Purpose
Keeps Rockchip SoC IO-domain voltage-selection bits synchronized with the actual regulator voltages supplying each IO rail, preventing mismatches between external rail voltage and internal IO configuration.

## Important APIs/Data Structures
- `struct rockchip_iodomain_supply` stores a regulator, notifier, index, and parent domain.
- `struct rockchip_iodomain_soc_data` supplies GRF offset, supply names, optional init hook, and optional custom write function.
- `struct rockchip_iodomain` stores device, GRF regmap, SoC data, supplies, and selected write callback.
- Generic `rockchip_iodomain_write()` writes one bit in a hiword-mask GRF register; `rk3568_iodomain_write()` handles split RK3568 PMU GRF registers.
- `rockchip_iodomain_notify()` handles regulator voltage pre-change, change, and abort events.

## Control Flow
Probe matches SoC data, obtains the GRF regmap from the parent syscon or legacy `rockchip,grf` phandle, then iterates up to 16 named supplies. For each present regulator it reads the current voltage, rejects values above 3.6 V, writes the corresponding 1.8 V/3.3 V IO-domain bit, and registers a notifier. After supplies are set up, an optional SoC init hook switches special domains from GPIO/manual control to framework control. Notifiers program the IO-domain before voltage increases and after voltage changes/aborts. Remove unregisters all notifiers.

## Dependencies
Depends on OF platform devices, syscon/regmap, regulator consumer/notifier APIs, and per-SoC DT bindings naming the IO supply regulators.

## Integration Points
Compatible strings cover PX30, RK3188, RK3228, RK3288, RK3308, RK3328, RK3368, RK3399, RK3568, RV1108, and RV1126 IO-domain blocks. Regulators are named from the SoC data arrays, and the GRF regmap is the hardware programming backend.

## Risks
Voltage thresholds are fixed: above 1.98 V is treated as 3.3 V and above 3.6 V is an error. Missing optional supplies are tolerated, so DT omissions can leave domains unmanaged. Notifier ordering is important; if pre-change writes fail, voltage increases should be blocked with `NOTIFY_BAD`.

## Test/Build Signals
Build with `CONFIG_ROCKCHIP_IODOMAIN`. Runtime validation includes successful regulator acquisition, initial writes matching rail voltages, notifier activity during regulator changes, and no critical over-voltage messages.
