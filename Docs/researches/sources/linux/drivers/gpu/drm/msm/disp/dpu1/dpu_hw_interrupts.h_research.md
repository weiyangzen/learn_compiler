# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_interrupts.h

## Purpose
`dpu_hw_interrupts.h` declares the DPU interrupt hardware data structures and IRQ index mapping helpers. It defines the register groups and index encoding used across DPU IRQ registration, dispatch, and physical encoder interrupt setup.

## Important APIs/Data Structures
`enum dpu_hw_intr_reg` lists interrupt register groups, including top-level MDP, INTF, TE, and AD4 registers. Macros `DPU_IRQ_IDX`, `DPU_IRQ_REG`, and `DPU_IRQ_BIT` encode/decode interrupt indices, and `DPU_NUM_IRQS` defines table size. `struct dpu_hw_intr_entry` stores one callback, argument, and count per IRQ. `struct dpu_hw_intr` stores register maps, cached masks, lock, enabled register mask, selected register set, and callback table.

## Control Flow
The header itself only provides declarations and macros. The implementation initializes `struct dpu_hw_intr`, maps register/bit pairs into global IRQ indices, and dispatches callbacks from those indices.

## Dependencies
It depends on DPU register I/O, catalog, utility, and MDSS definitions, plus Linux types. It references `struct dpu_intr_reg`, which is defined privately in the implementation but pointed to by the public `dpu_hw_intr` object.

## Integration Points
Catalog entries store interrupt indices generated from this scheme, and physical encoders cache those indices in `dpu_encoder_phys.irq[]`. Core IRQ functions in the implementation use this header's encoding to register, read, and dispatch hardware events.

## Risks
The comment requires updates to stay synchronized with the implementation's interrupt register sets. Any change in enum order changes index encoding and can break catalog interrupt values. `DPU_IRQ_IDX` starts at 1, so zero is invalid and often used as "not present."

## Test/Build Signals
Build catches macro and structure users. Runtime validation includes correct IRQ callbacks for each catalog-provided interrupt, no invalid zero IRQ registration, and debugfs counts matching expected hardware events.
