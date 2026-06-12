# Research: sources/linux/drivers/gpu/drm/msm/msm_mdss.c

## Purpose
This file implements the Qualcomm MDSS top-level platform driver. It handles MDSS reset, MMIO mapping, interconnect votes, clocks, IRQ domain/chained IRQ dispatch, UBWC decoder setup, runtime/system PM, child device population, and platform driver registration.

## Important APIs/Data Structures
Key state is `struct msm_mdss`, containing device, MMIO, clocks, IRQ domain, UBWC config, register bus bandwidth, and MDP/reg-bus interconnect paths. Static helpers include `msm_mdss_parse_data_bus_icc_path()`, `msm_mdss_irq()`, IRQ mask/unmask/domain map helpers, UBWC setup variants, `msm_mdss_enable()`, `msm_mdss_disable()`, `msm_mdss_destroy()`, `msm_mdss_reset()`, `msm_mdss_init()`, and PM callbacks. Public registration functions are `msm_mdss_register()` and `msm_mdss_unregister()`.

## Control Flow
Probe calls `msm_mdss_init()`, which resets hardware, allocates state, obtains UBWC and match data, maps the MDSS region, resolves interconnects and clocks, creates an IRQ domain, installs a chained IRQ handler, and enables runtime PM. Probe then populates child platform devices. Runtime resume votes interconnect bandwidth, enables clocks, and configures UBWC registers when applicable. Runtime suspend disables clocks and drops bandwidth votes.

## Dependencies
It depends on platform devices, OF matching/population, IRQ domains and chained IRQs, clocks, interconnects, resets, runtime PM, Qualcomm UBWC config, and generated MDSS register definitions.

## Integration Points
The driver is the parent for MDP5/DPU/DSI/HDMI/eDP display components. Child IRQs are routed through its IRQ domain. KMS backends rely on MDSS runtime PM and UBWC setup before accessing display hardware.

## Risks
Incorrect interconnect votes can prevent clocks/register access or cause bandwidth failures. UBWC programming is SoC-data-sensitive and unsupported decoder versions only log errors. IRQ mask state is software-tracked with memory barriers. MDP5 uses a fixed optional clock list, while newer MDSS uses all clocks from device tree.

## Test/Build Signals
Signals include successful probe and child population, runtime PM enable/disable transitions, correct IRQ dispatch to child domains, UBWC register programming for supported SoCs, and OF match data covering target compatible strings.
