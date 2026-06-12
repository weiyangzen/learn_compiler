# Research: sources/linux/drivers/phy/st/phy-stm32-combophy.c

## Purpose
This driver controls the STM32MP25 COMBOPHY block used as either USB3 or PCIe PHY. It selects protocol mode, configures the PLL from kernel or pad reference clocks, applies optional PCIe impedance/vswing/equalizer tuning, manages clocks/reset/isolation, and handles wake-capable suspend paths.

## Important APIs/Data Structures
`struct stm32_combophy` stores the PHY, syscfg regmap, MMIO base, reset, clock bulk array, selected type, init state, and wake IRQ. `struct clk_impedance` plus `imp_lookup[]` maps output impedance and voltage swing properties to register encodings. `stm32_combophy_phy_data` exposes `.init` and `.exit`.

## Control Flow
Probe maps MMIO, gets required `apb`/`ker` and optional `pad` clocks, gets reset, looks up STM32MP25 syscfg, creates the PHY, optionally requests wake IRQ, enables runtime PM, and registers custom xlate. Xlate validates `PHY_TYPE_USB3` or `PHY_TYPE_PCIE` and rejects USB3 with pad clock. Init enables clocks, writes mode, configures PLL/syscfg, deasserts reset, polls PHY status, enables PCIe reference generation when needed, and marks initialized. Exit disables protocol-specific bits, isolation, clocks, and runtime PM reference.

## Dependencies
The driver uses clk bulk APIs, reset, regmap/syscon by compatible, platform MMIO, generic PHY, runtime PM, system sleep PM, and `dt-bindings/phy/phy.h`.

## Integration Points
The compatible is `st,stm32mp25-combophy`. PCIe and USB3 controllers select the mode through a one-cell PHY argument. DT tuning properties include `st,output-micro-ohms`, `st,output-vswing-microvolt`, `st,rx-equalizer`, `st,ssc-on`, and `wakeup-source`.

## Risks
PLL setup accepts only specific reference clock rates; unsupported board clocks fail init. The equalizer validation compares against a mask value, so maintainers must preserve field semantics carefully. Wake handling assumes the PHY is initialized when enabling IRQ wake during noirq suspend.

## Test/Build Signals
Build is controlled by `CONFIG_PHY_STM32_COMBOPHY`. Runtime signals include PLL-lock polling success, correct USB3/PCIe mode selection, working wake IRQ setup when requested, and no clock leaks across init/exit and suspend/resume.
