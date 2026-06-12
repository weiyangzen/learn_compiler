# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_cfg_qm_tensor_0_regs.h

## Purpose
Defines tensor slot 0 for the QM-backed TPC0 configuration path. This is the queued counterpart to the direct tensor descriptor, with base address, padding/config metadata, five dimension pairs, and high-word size/stride extensions.

## Important APIs/Data Structures
The API is the `mmDCORE0_TPC0_CFG_QM_TENSOR_0_*` family. The published macros collectively describe one complete tensor descriptor consumed by the QM-backed launch path. The header exports 20 address macros over the range `0x400B5DC`-`0x400B628`; representative entries are `mmDCORE0_TPC0_CFG_QM_TENSOR_0_BASE_ADDR_LOW`, `mmDCORE0_TPC0_CFG_QM_TENSOR_0_BASE_ADDR_HIGH`, `mmDCORE0_TPC0_CFG_QM_TENSOR_0_PADDING_VALUE`, `mmDCORE0_TPC0_CFG_QM_TENSOR_0_TENSOR_CONFIG`, `mmDCORE0_TPC0_CFG_QM_TENSOR_0_DIM_0_SIZE`, `mmDCORE0_TPC0_CFG_QM_TENSOR_0_DIM_0_STRIDE`.

## Control Flow
Program base address and tensor configuration, fill dimensions 0 through 4, then let queue-manager logic consume the descriptor together with the QM kernel configuration state.

## Dependencies
Depends on the same tensor semantics as the direct path plus QM orchestration that decides when the descriptor becomes visible to execution.

## Integration Points
Integrates with QM-based TPC0 launch packaging and pairs with `dcore0_tpc0_cfg_qm_regs.h` and the QM sync-object header.

## Risks
The same dimensional and high-word risks from the direct tensor path apply here, plus the possibility of accidentally updating the direct descriptor bank instead of the QM mirror.

## Test/Build Signals
Build signal is minimal. Runtime traces and successful QM-launched kernels are the practical validation signals.
