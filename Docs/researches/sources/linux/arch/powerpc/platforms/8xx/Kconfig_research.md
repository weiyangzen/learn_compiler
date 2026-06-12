# Research: sources/linux/arch/powerpc/platforms/8xx/Kconfig

## Purpose
This Kconfig file defines the selectable platform policy for `sources/linux/arch/powerpc/platforms/8xx/Kconfig`. It contributes menu structure, platform symbols, and dependency rules that decide whether the related PowerPC support code is even compiled; the visible symbols here include `CPM1`, `MPC8XXFADS`, `MPC86XADS`, `MPC885ADS`, `PPC_EP88XC`, `PPC_ADDER875`, `TQM8XX`, `8xx_GPIO`, ....

## Important APIs/Data Structures
The important structures here are configuration symbols rather than C types: `CPM1`, `MPC8XXFADS`, `MPC86XADS`, `MPC885ADS`, `PPC_EP88XC`, `PPC_ADDER875`, `TQM8XX`, `8xx_GPIO`, `8xx_CPU15`, `NO_UCODE_PATCH`, `USB_SOF_UCODE_PATCH`, `I2C_SPI_UCODE_PATCH`, .... They encode feature visibility, dependency edges, and implied architecture capabilities.

## Control Flow
Control flow here is declarative: Kconfig parses the local menu and symbol blocks top-to-bottom, evaluates each dependency expression, and exposes the resulting symbols to parent architecture menus without delegating to additional nested platform Kconfig files.

## Dependencies
Kconfig dependency expressions and `select` clauses are the critical dependency mechanism here, because they can silently pull in common platform infrastructure such as MPIC, I8259, CPM, or paravirtual support.

## Integration Points
This file integrates with the larger architecture configuration tree through `source` directives and symbol references from architecture, driver, and platform menus.

## Risks
Kconfig risk is mis-selection rather than runtime failure: a wrong dependency, `select`, or default can make platform code unreachable, pull in incompatible infrastructure, or hide required symbols from downstream board configurations.

## Test/Build Signals
Build visibility is controlled directly by Kconfig symbols such as `CPM1`, `MPC8XXFADS`, `MPC86XADS`, `MPC885ADS`, `PPC_EP88XC`, `PPC_ADDER875`, `TQM8XX`, `8xx_GPIO`, `8xx_CPU15`, `NO_UCODE_PATCH`, ....
