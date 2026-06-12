# Research: sources/linux/drivers/thunderbolt/clx.c

## Purpose
This file manages Thunderbolt/USB4 CLx low-power states on high-speed lanes. It initializes current CLx state, validates support, enables requested states on both ends of a link, masks Titan Ridge objections, and disables states on teardown.

## Important APIs/Data Structures
Public APIs are `tb_port_clx_is_enabled()`, `tb_switch_clx_init()`, `tb_switch_clx_enable()`, and `tb_switch_clx_disable()`. State is stored in `sw->clx`; the module parameter `clx` controls global enablement. Important helpers are `tb_port_clx_supported()`, `tb_port_clx_set()`, `tb_switch_pm_secondary_resolve()`, and `tb_switch_mask_clx_objections()`.

## Control Flow
Initialization ignores ICM, host routers, unsupported routers, and quirks, then reads upstream and downstream port CLx enables and records the current mode. Enable validates the mask, checks parent and child support, rejects CL2 on pre-v2 USB4 routers, resolves PM secondary lane ownership, verifies both ports support the requested states, enables upstream then downstream, masks Titan Ridge objections, and records the state. Disable clears enabled states on both ports unless unplugged.

## Dependencies
It depends on Thunderbolt config-space accessors, USB4/Titan Ridge detection, lane adapter register definitions, low-power capability offsets, LC/USB4 CLx support helpers, and switch topology helpers from `tb.h`.

## Integration Points
Connection manager code calls these functions during router setup and teardown. The module parameter allows disabling CLx globally for debug or platform issues.

## Risks
CLx is intentionally blocked for dual single-lane links and xdomain links; missing those conditions could break connectivity. Partial enable failure must roll back upstream state, which the code handles. Titan Ridge objection masking depends on upstream port numbering.

## Test/Build Signals
Runtime signals include debug logs showing current/enabled/disabled CLx mode, `-EOPNOTSUPP` for unsupported links, successful CL0s/CL1/CL2 enablement on v2 USB4 routers, and clean rollback on injected write failures.
