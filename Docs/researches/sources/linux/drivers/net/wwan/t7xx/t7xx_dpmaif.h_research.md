# Research: sources/linux/drivers/net/wwan/t7xx/t7xx_dpmaif.h

## Purpose
Declares the low-level T7xx DPMAIF hardware interface. It defines queue counts, timeout constants, interrupt types and masks, queue parameter structures, hardware state structures, and function prototypes consumed by higher-level DPMAIF HIF code.

## Important APIs/Data Structures
`DPMAIF_RXQ_NUM` is 2 and `DPMAIF_TXQ_NUM` is 5. `struct dpmaif_hw_info` stores device pointer, PCIe base, DL queue hardware state, UL queue hardware state, and interrupt enable masks. `struct dpmaif_hw_params` carries DMA base/count arrays for DRB, packet BAT, fragment BAT, and PIT tables. `enum dpmaif_hw_intr_type` categorizes UL done/empty/errors and DL done/errors. `struct dpmaif_hw_intr_st_para` returns decoded interrupt events.

## Control Flow
The header defines the contract: HIF code allocates coherent rings, fills `dpmaif_hw_params`, calls `t7xx_dpmaif_hw_init`, then uses add-count and interrupt APIs to exchange credits and completions with hardware.

## Dependencies
Depends on Linux bit macros and integer types. It assumes register constants from `t7xx_reg.h` are used by the implementation but does not include them directly.

## Integration Points
Included by `t7xx_dpmaif.c`, `t7xx_hif_dpmaif.c`, RX code, and TX code. It links software queue state with DPMAIF hardware register programming.

## Risks
Queue counts and interrupt enum ordering are shared across HIF and hardware code. Mismatches can dispatch interrupts to the wrong queue or refill the wrong ring. Hardware buffer sizing constants such as MTU, BAT packet buffer size, and fragment size affect DMA allocation and packet assembly.

## Test/Build Signals
Compilation validates prototypes across DPMAIF submodules. Runtime validation should verify all interrupt enum values map to correct HIF handlers and that hardware parameters match allocated ring sizes.
