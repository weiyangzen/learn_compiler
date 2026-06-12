# Research: sources/linux/drivers/pwm/pwm-dwc.h

## Purpose
`pwm-dwc.h` defines the shared register layout, data structures, inline MMIO helpers, and exported allocator declaration for DesignWare PWM support.

## Important APIs/Data Structures
- Register macros such as `DWC_TIM_LD_CNT(n)`, `DWC_TIM_LD_CNT2(n)`, and `DWC_TIM_CTRL(n)` describe per-timer offsets.
- `DWC_TIMERS_TOTAL` defines eight timers per PWM chip.
- `struct dwc_pwm_info` describes block count and block size for a transport.
- `struct dwc_pwm_drvdata` stores transport-level data and chip pointers.
- `struct dwc_pwm_ctx` stores suspend context for one timer.
- `struct dwc_pwm` stores per-chip MMIO base, `clk_ns`, and context array.
- `dwc_pwm_readl()` and `dwc_pwm_writel()` are shared raw register helpers.

## Control Flow
The header has no runtime control flow, but it shapes the flow between `pwm-dwc-core.c` and `pwm-dwc.c`: bus code allocates or stores `dwc_pwm_drvdata`, calls `dwc_pwm_alloc()`, sets `dwc_pwm.base`, and the core uses the register macros and helpers for apply/get-state operations.

## Dependencies
The header assumes Linux bit macros, MMIO accessors from includers, `struct device`, and `struct pwm_chip`. It also declares `MODULE_IMPORT_NS("dwc_pwm")` so users import the namespace containing `dwc_pwm_alloc()`.

## Integration Points
It is included by both the shared DesignWare core and the PCI binding. Any new transport binding would include this header and provide MMIO base assignment plus chip registration.

## Risks
Register offsets are the contract with the hardware; incorrect offsets affect every DesignWare transport. The fixed total of eight timers must match the IP instance. Shared structures couple PM save/restore in the PCI binding to the core's register model.

## Test/Build Signals
Build signals are successful compilation of both `pwm-dwc-core.o` and `pwm-dwc.o`. Runtime validation comes indirectly from DesignWare apply/get-state tests, PM context save/restore, and per-timer offset checks across all eight channels.
