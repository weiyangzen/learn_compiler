# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/cpu_pll_regs.h

## Purpose
This auto-generated header exposes the Goya CPU PLL register map. It is the low-level address definition needed to tune, switch, gate, and monitor the clock source feeding CPU-related logic.

## Important APIs/Data Structures
- Core PLL parameter registers: `mmCPU_PLL_NR`, `mmCPU_PLL_NF`, `mmCPU_PLL_OD`, `mmCPU_PLL_NB`, `mmCPU_PLL_CFG`.
- Lock and reset controls: `mmCPU_PLL_LOSE_MASK`, `mmCPU_PLL_LOCK_INTR`, `mmCPU_PLL_LOCK_BYPASS`, `mmCPU_PLL_DATA_CHNG`, `mmCPU_PLL_RST`.
- Divider programming banks: `mmCPU_PLL_DIV_FACTOR_0..3`, matching `DIV_FACTOR_CMD`, `DIV_SEL`, `DIV_EN`, and `DIV_FACTOR_BUSY`.
- Clock distribution and relaxation: `mmCPU_PLL_CLK_GATER`, `mmCPU_PLL_CLK_RLX_0..3`.
- Measurement and stability registers: `mmCPU_PLL_REF_CNTR_PERIOD`, `mmCPU_PLL_REF_LOW_THRESHOLD`, `mmCPU_PLL_REF_HIGH_THRESHOLD`, `mmCPU_PLL_PLL_NOT_STABLE`, `mmCPU_PLL_FREQ_CALC_EN`.

## Control Flow
Typical consumer flow is: program PLL multiplication/division parameters, trigger data-change or reset actions, wait for lock/busy conditions to settle, select and enable output dividers, then optionally gate or measure clocks. Stability monitoring registers close the loop for validation.

## Dependencies
This header defines only offsets. Correct use depends on external bit masks, MMIO helpers, and clock-management code that understands safe sequencing for PLL reprogramming.

## Integration Points
- Early platform clock initialization.
- Dynamic frequency or divider changes for CPU-domain clocks.
- Diagnostics for lock loss or unstable reference clocks.

## Risks
- PLL programming is sequencing-sensitive; incorrect order can hang or destabilize the CPU clock domain.
- Divider banks and busy flags imply asynchronous update behavior that callers must respect.
- Raw offsets without semantic wrappers increase the chance of unsafe experimental writes.

## Test/Build Signals
Compilation ensures symbol availability. Meaningful runtime signals are successful lock acquisition, stable measured frequency, correct divider switching, and no lock-loss or unstable-clock indications after reconfiguration.
