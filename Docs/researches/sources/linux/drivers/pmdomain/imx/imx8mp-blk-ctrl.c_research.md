# Research: sources/linux/drivers/pmdomain/imx/imx8mp-blk-ctrl.c

## Purpose
This file implements i.MX8MP-specific HSIO and HDMI block-control PM-domain providers. It adds block-specific register programming, HSIO PLL clock provider registration, interconnect bandwidth hints, upstream GPC-domain notifiers, and generic power sequencing around bus and peripheral domains.

## Important APIs/Data Structures
`struct imx8mp_blk_ctrl` stores the device, bus-domain notifier, bus power device, regmap, domain array, onecell data, and block-specific `power_on`/`power_off` function pointers. `struct imx8mp_blk_ctrl_domain_data` describes per-domain clocks, interconnect paths, GPC domain name, and flags. `struct imx8mp_blk_ctrl_domain` embeds `struct generic_pm_domain`, stores clocks/paths/upstream power device, a notifier for the upstream domain, and an integer domain ID.

HSIO PLL support is implemented through `struct clk_hsio_pll` and `clk_hsio_pll_ops`. Main control callbacks include `imx8mp_blk_ctrl_power_on`, `imx8mp_blk_ctrl_power_off`, `imx8mp_blk_ctrl_probe`, `imx8mp_blk_ctrl_remove`, `imx8mp_hsio_blk_ctrl_power_on/off`, `imx8mp_hdmi_blk_ctrl_power_on/off`, and bus/GPC notifiers.

## Control Flow
Probe maps registers, creates a regmap, attaches the `bus` domain, installs block-specific callbacks from match data, builds each child genpd, attaches the named upstream GPC domain, registers a notifier that blocks upstream power-off while the child genpd is still on, initializes genpd as off, registers a onecell provider, registers the bus-domain notifier, and optionally registers the HSIO PLL clock provider.

Power-on resumes the bus domain, enables domain clocks, performs HSIO or HDMI register programming, resumes the upstream GPC domain, sets interconnect bandwidth, and disables temporary clocks. Power-off enables clocks, reverses block-specific register programming, disables clocks, then puts the upstream GPC and bus domains. HDMI and HSIO bus notifiers handle handshake-specific setup; HSIO additionally keeps USB clocks briefly enabled during ADB handshakes.

## Dependencies
The driver depends on generic PM domains, runtime PM, genpd notifiers, clocks and clock-provider APIs, MMIO regmap, interconnect APIs, OF matching, and i.MX8MP power dt-bindings. It is built with `CONFIG_IMX8M_BLK_CTRL` according to the local Makefile.

## Integration Points
It binds to `fsl,imx8mp-hsio-blk-ctrl` and `fsl,imx8mp-hdmi-blk-ctrl`. It consumes upstream GPCv2 PM domains by name, exposes block-internal domains through a onecell provider, and supplies the `hsio_pll` clock for HSIO consumers.

## Risks
The upstream GPC notifier returning `NOTIFY_BAD` is a critical guard against powering off a parent while a block-control child is still on. Clock enables during power-off are unusual but needed for register access and reset propagation. HSIO PLL parameters are hardcoded to 100 MHz behavior. HDMI reset/clock state must be explicitly cleared on bus power-up because hardware does not clear it on domain power-down. This source snapshot shows a duplicated `num_clks` declaration in the HSIO notifier, which would be a build risk in this corpus.

## Test/Build Signals
Build with clock provider, interconnect, runtime PM, and i.MX8MP dt-bindings. Runtime tests should cover HSIO USB/PCIe/PHY domains, HDMI subdomains, HSIO PLL prepare/unprepare/is-prepared, GPC notifier blocking, bus-domain notifier action sequences, interconnect fallback/deferral, and suspend/resume reference balancing.
