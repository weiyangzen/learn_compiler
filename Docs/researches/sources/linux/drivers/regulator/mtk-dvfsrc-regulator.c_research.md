# Research: sources/linux/drivers/regulator/mtk-dvfsrc-regulator.c

## Purpose

This driver exposes MediaTek DVFS Resource Collector voltage levels as regulator devices. Rather than programming PMIC registers directly, it translates regulator selector operations into DVFSRC command requests and queries.

## Important APIs and Data Structures

- `enum dvfsrc_regulator_id` defines VCORE and VSCP logical regulator IDs.
- `struct dvfsrc_regulator_pdata` stores a chip-specific descriptor array and count.
- `MTK_DVFSRC_VREG()` creates table-based `struct regulator_desc` entries.
- `dvfsrc_get_cmd()` maps regulator IDs to `MTK_DVFSRC_CMD_VCORE_LEVEL` or `MTK_DVFSRC_CMD_VSCP_LEVEL`.
- `dvfsrc_vcore_ops` implements list, get selector, and set selector callbacks.

## Control Flow

`dvfsrc_vcore_regulator_probe()` obtains chip-specific match data, then registers each descriptor in the selected table. `dvfsrc_set_voltage_sel()` maps the regulator ID to a DVFSRC command and calls `mtk_dvfsrc_send_request()` with the selector as the requested level. `dvfsrc_get_voltage_sel()` maps the same ID to a query command and returns the value from `mtk_dvfsrc_query_info()`.

## Dependencies

The driver depends on the MediaTek DVFSRC subsystem API in `linux/soc/mediatek/dvfsrc.h`, OF match data, and regulator core support. The helper `to_dvfsrc_dev()` assumes the regulator platform device's parent is itself a child of the DVFSRC device.

## Integration Points

Compatible strings select voltage tables for MT6873, MT6893, MT8183, MT8192, MT8195, and MT8196 variants. Descriptor names are `dvfsrc-vcore` and, on variants that support it, `dvfsrc-vscp`. Consumers use standard regulator APIs while DVFSRC owns the actual performance/voltage coordination.

## Risks

Selectors are forwarded directly as DVFSRC levels; the driver assumes descriptor voltage-table ordering matches firmware/hardware DVFSRC level numbering. Parent-child device topology is encoded in pointer walking, so platform instantiation changes can break command routing. Only voltage selector operations are implemented; enable, disable, status, mode, and current-limit APIs are intentionally absent.

## Test and Build Signals

Build should validate DVFSRC command enums and regulator helper APIs. Probe testing should confirm each compatible picks the expected descriptor count and voltage table. Runtime tests should verify selector set/get calls reach the DVFSRC parent, invalid IDs return `-EINVAL`, and VCORE/VSCP tables match SoC operating points.
