# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-stm32.c

## Purpose
This file is the STM32 MCU/MP DWMAC glue layer. It manages TX/RX/syscfg/ETH clocks, programs SYSCFG mode registers for MII/GMII/RMII/RGMII, validates external ETH clock frequency, handles low-power stop clock and wake IRQ setup, and integrates STM32-specific suspend/resume behavior with stmmac.

## Important APIs/data structures
`struct stm32_dwmac` stores all clocks, syscon fields, clock-selection properties, wake IRQ, mode mask, speed, ops, and device. `struct stm32_ops` supplies SoC-family callbacks and flags for MCU, MP1, MP13, and MP25. Important functions are `stm32_dwmac_clk_enable()`, `stm32_dwmac_init()`, `stm32mp1_set_mode()`, `stm32mcu_set_mode()`, `stm32mp1_parse_data()`, `stm32_dwmac_suspend()`, `stm32_dwmac_resume()`, and `stm32_dwmac_remove()`.

## Control flow
Probe gets stmmac resources and DT data, allocates private state, loads match ops, parses clocks/syscon/family data, sets LPI clock capability and PM callbacks, initializes hardware mode and clocks, optionally keeps RX clock enabled for suspend, calls `stmmac_dvr_probe()`, and balances clocks on errors. Remove unregisters stmmac, disables the extra suspend RX clock, disables normal clocks, and clears wake IRQ setup.

## Dependencies
Dependencies include `mac-clk-tx`, `mac-clk-rx`, family-specific `eth-ck`, `ethstp`, optional `syscfg-clk`, `st,syscon`, mode mask for some MP variants, optional wake IRQ `stm32_pwr_wakeup`, and clock-selection booleans such as `st,ext-phyclk`, `st,eth-clk-sel`, and `st,eth-ref-clk-sel`. Compatibles cover `st,stm32-dwmac`, `st,stm32mp1-dwmac`, `st,stm32mp13-dwmac`, and `st,stm32mp25-dwmac`.

## Integration points
Stmmac receives `bsp_priv`, custom suspend/resume callbacks, and TX LPI clock capability. This driver performs initial mode/clock enable before `stmmac_dvr_probe()` rather than relying only on stmmac init callbacks.

## Risks
Clock source selection is subtle: `eth-ck` enablement depends on PHY mode and DT booleans, and its rate is validated only when enabled. MP13 requires a syscon mode mask in DT. Wake IRQ setup is only enabled when no `eth-ck` is present and a wake IRQ exists. Clock balancing includes an extra RX enable for suspend, making error/remove paths sensitive.

## Test/build signals
Build requires clocks, syscon/regmap, PM wake IRQ, and stmmac platform support. Runtime validation should cover each compatible, supported PHY modes, ETH clock rates 25/50/125 MHz, wake IRQ setup/cleanup, suspend/resume in low-power stop mode, and failure cleanup after stmmac probe errors.
