# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/psoc_reset_conf_regs.h

## Purpose
This auto-generated header assigns MMIO offsets for the Gaudi2 `PSOC_RESET_CONF` block. It defines where firmware or kernel driver code programs reset-source policies, grouped unit-reset controls, and clock/reset control registers for the platform SoC and many replicated engine domains.

## Important APIs/data structures
The file exports only register-address macros. The register space falls into three major patterns:
- `mmPSOC_RESET_CONF_<domain>_<reason>_RST_CFG` registers for reset-source policy, repeated across reasons such as `PRSTN`, `SOFT`, `FW`, `WD`, `MNL`, `FLR`, `ECC_DERR`, and `SW`.
- `mmPSOC_RESET_CONF_<domain>_UNIT_RST_CTRL` registers for per-domain unit reset control.
- `mmPSOC_RESET_CONF_<instance>_CLK_RST_CTRL` registers for per-instance reset selector and clock-disable control.

The covered domains include platform blocks (`PSOC`, `CPU`, `ARC`, `SIF`, `SRAM`, `PCIE_CTRL`, `PCIE_PHY_CFG`, `PCIE_IF`, `PMMU`, `PM`, `TS`, `TS_IF`, `PLL_*`, `XBAR`), compute/acceleration blocks (`TPC`, `TPC_DIV`, `MME_EUS`, `ROTATOR`, `VIDEO_DEC`, `HBM_MC`, `HIF_HMMU`), and transport/data-movement blocks (`DDMA`, `KDMA`, `PDMA`, `NIC`, `NIC_PRT`, `NIC_CH`, `ARC_SS`, `SM`, `SFT_XFT_TFT`).

## Control flow
The file is declarative, but the register layout implies a configuration sequence:
1. Program per-domain reset-source enable registers for the types of reset that should affect a domain.
2. Program `*_UNIT_RST_CTRL` registers to set grouped unit-level reset behavior.
3. Program instance-level `*_CLK_RST_CTRL` registers to choose reset selection and clock gating for each replicated engine.

Address ordering is regular and monotonic, which supports table-driven initialization code. The broad pattern also implies that loops over engine instances are practical in the consuming driver.

## Dependencies
- Strongly paired with `psoc_reset_conf_masks.h`, which defines the legal fields inside these MMIO words.
- Depends on the Gaudi2 MMIO mapping established elsewhere in the driver stack so these offsets can be written to device registers.
- Fits the same auto-generated ASIC register convention used throughout `include/gaudi2/asic_reg`.

## Integration points
- Early boot and reset code can use the `*_RST_CFG` region to define which resets propagate into each hardware island.
- Recovery paths can target domains such as `ROTATOR`, `TPC`, `HBM_MC`, `NIC`, or `VIDEO_DEC` without hard-coding offsets.
- Clock and reset sequencing code can use the instance-level `*_CLK_RST_CTRL` registers for fine-grained enable/disable operations on specific engines and ports.
- Platform firmware coordination code can align software-visible reset causes like watchdog, firmware, FLR, and ECC double error with the hardware reset fabric.

## Risks
- The file exposes a large, repetitive surface area; copy/paste mistakes in consuming code could select the wrong domain or instance while still looking syntactically valid.
- Some domains are aggregate (`TPC_DIV`, `HBM_DIV`, `ARC_SS`), while others are per-instance (`TPC_0`, `NIC_11`, `VIDEO_DEC_9`); mixing those levels could produce partial or overly broad reset behavior.
- The header gives offsets only, not access policy, ordering requirements, or side effects. Runtime documentation must come from surrounding driver logic or hardware specs.
- Because register names are auto-generated, semantic nuances such as active-high versus active-low reset selection are not expressed here.

## Test/build signals
- Build signal: pure macro header with no code paths; success means downstream code can include and reference the register names.
- Structural signal: the address map is highly regular, which is suitable for generated validation or table-driven smoke checks.
- Runtime signal: correct integration should produce stable reset propagation and clock-control behavior across all named engine domains.
