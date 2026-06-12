# Research: sources/linux/drivers/regulator/stw481x-vmmc.c

## Purpose
This file implements the STw4810/STw4811 VMMC regulator driver. It exposes one table-voltage VMMC regulator for MMC supply control through the parent STw481x regmap.

## Important APIs and Data Structures
`stw481x_vmmc_voltages` is the selector-to-voltage table, including duplicated 1.8 V entries. `stw481x_vmmc_ops` uses table voltage listing plus regmap enable, disable, status, get selector, and set selector helpers. `vmmc_regulator` describes the enable and VSEL fields in `STW_CONF1`, including a composite enable mask and `enable_val`.

## Control Flow
Probe gets the parent `struct stw481x` from platform data, first clears `STW_CONF2_VMMC_EXT` to disable external VMMC, builds regulator config with the parent regmap and OF init data, registers the VMMC descriptor, and logs success. All later regulator operations are handled by generic regmap helpers.

## Dependencies
The driver depends on the STw481x MFD header and parent platform data, regmap, platform devices, OF regulator parsing, and the regulator framework. The compatible string is `st,stw481x-vmmc`.

## Integration Points
The parent STw481x device supplies the regmap and creates the platform device. Consumers bind to the `VMMC` regulator and select one of the table voltages. The probe-time external VMMC disable integrates internal regulator control with the parent chip's configuration.

## Risks
The driver assumes platform data is present and valid; there is no null check before using `stw481x->map`. The enable mask combines power-down and level-shifter status bits, so hardware semantics must match the regulator-core enable helper expectations. The enable time is marked as a FIXME and may be inaccurate.

## Test and Build Signals
Build validation requires STw481x MFD, regmap, OF, and regulator support. Runtime checks should verify external VMMC is disabled at probe, VMMC registration succeeds, all voltage table selectors program correctly, enable and disable manipulate `STW_CONF1` as expected, and board constraints select safe MMC voltages.
