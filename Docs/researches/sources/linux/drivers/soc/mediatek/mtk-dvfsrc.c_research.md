# Research: sources/linux/drivers/soc/mediatek/mtk-dvfsrc.c

## Purpose
This file implements the MediaTek DVFSRC driver, which accepts bandwidth, OPP, VCORE, and VSCP requests and programs the Dynamic Voltage and Frequency Scaling Resource Collector hardware.

## Important APIs/Data Structures
`struct mtk_dvfsrc` is the per-device state. `struct dvfsrc_soc_data` supplies per-SoC register maps, bandwidth units, OPP descriptors, and function pointers for level get/set/wait operations. Exported APIs are `mtk_dvfsrc_send_request()` and `mtk_dvfsrc_query_info()`. OPP tables are represented by `struct dvfsrc_opp` and `struct dvfsrc_opp_desc`.

## Control Flow
Probe maps registers, enables the clock, initializes firmware via `arm_smccc_smc()`, discovers DRAM type or hardware OPP tables, populates child devices, and starts DVFSRC through another SMC call. Requests switch on command type, program bandwidth or level registers, wait for DVFSRC idle, then wait for the requested OPP or VCORE target.

## Dependencies
The driver depends on ARM SMCCC, clocks, MMIO, OF platform population, polling helpers, and the public MediaTek DVFSRC command API. Supported compatibles include MT6893, MT8183, MT8195, and MT8196.

## Integration Points
Child devices populated under DVFSRC can include interconnect and regulator providers. Other drivers call the exported request/query helpers to influence DRAM bandwidth and voltage/performance levels.

## Risks
SoC behavior is highly table-driven; a wrong register map or OPP descriptor can produce incorrect voltage or memory frequency requests. Poll timeouts are short and request paths run atomically, so slow hardware or firmware failures surface as warnings and errors. Hardware OPP discovery for v4 relies on firmware-programmed gear tables being valid.

## Test/Build Signals
Build requires `CONFIG_MTK_DVFSRC` and `ARCH_MEDIATEK`. Runtime signals include successful SMC init/start, detected DRAM type or discovered gear tables, child device population, and request calls that complete without idle or level wait timeouts.
