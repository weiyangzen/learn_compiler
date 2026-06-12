# Research: sources/linux/drivers/pmdomain/imx/scu-pd.c

## Purpose
This file implements firmware-backed i.MX SCU power domains. It enumerates SCFW resource ranges, creates one generic PM domain per owned resource, and powers resources on or into low-power mode through SCU RPC calls.

## Important APIs/Data Structures
RPC payloads are modeled by `struct imx_sc_msg_req_set_resource_power_mode` and `struct imx_sc_msg_req_get_resource_power_mode`. `struct imx_sc_pm_domain` embeds a generic PM domain, a fixed-size name, and an SCU resource ID. `struct imx_sc_pd_range` describes groups of consecutive SCU resources, optional numeric postfixes, and starting indexes. `struct imx_sc_pd_soc` points to the range table.

Important functions include `imx_sc_pd_get_console_rsrc`, `imx_sc_get_pd_power`, `imx_sc_pd_power`, `imx_scu_pd_xlate`, `imx_scu_add_pm_domain`, `imx_scu_init_pm_domains`, and `imx_sc_pd_probe`. The large `imx8qxp_scu_pd_ranges` table defines the supported resource domains.

## Control Flow
Probe obtains the global SCU IPC handle, gets match data, records the console resource if stdout has a `power-domains` phandle, and initializes domains from the SoC range table. Initialization counts possible resources, allocates onecell data, walks every range/index, skips unowned resources using SCU resource-manager ownership checks, creates genpds for valid resources, and registers a onecell provider with a custom xlate function.

Power-on/off builds an SCU PM RPC message for the domain resource and requests `IMX_SC_PM_PW_MODE_ON` or `IMX_SC_PM_PW_MODE_LP`. Console resources are kept busy during no-console-suspend power-off. Initial genpd state is inferred by querying the current SCU resource power mode.

## Dependencies
The driver depends on i.MX SCU firmware IPC, SCU PM and RM service definitions, resource dt-bindings, console state, OF phandle parsing, generic PM domains, platform drivers, and devm allocation. It binds to `fsl,imx8qxp-scu-pd` and `fsl,scu-pd`.

## Integration Points
Consumers use the SCU provider through `power-domains` where the phandle argument is an SCFW resource ID. The custom xlate function maps resource IDs rather than dense indices. The console resource guard integrates with `console_suspend_enabled` to avoid powering down an active UART console during suspend.

## Risks
The provider only creates domains for resources owned by the partition, so unavailable resources become lookup failures. Name generation is limited by `IMX_SCU_PD_NAME_SIZE`. `imx_sc_get_pd_power` logs RPC failures but still returns the response mode field, so failed queries can affect initial state. The call to `of_genpd_add_provider_onecell` is not checked in the displayed code. Resource range data is large and easy to desynchronize from firmware bindings.

## Test/Build Signals
Build with `CONFIG_IMX_SCU_PD` and SCU firmware headers. Runtime tests should cover owned and unowned resources, custom xlate by resource ID, console no-suspend protection, RPC failure handling, initial on/off state detection, and representative domains from each range in the i.MX8QXP table.
