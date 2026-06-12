# Research: sources/linux/drivers/net/ethernet/broadcom/bnx2x/bnx2x_init.h

## Purpose

`bnx2x_init.h` defines the firmware initialization operation format, initialization phases/modes/blocks, queue/COS mapping helpers, congestion-management initialization helpers, ILT metadata, SRC entry shape, and parity configuration helpers for the bnx2x driver.

The header mixes ABI definitions for generated init scripts with inline hardware programming helpers used during device bring-up, DCB/COS configuration, congestion-management setup, and parity enable/disable/clear flows.

## Important APIs/Data Structures

- Init operation encoding:
  - Operation opcodes include `OP_RD`, `OP_WR`, `OP_SW`, `OP_ZR`, `OP_ZP`, `OP_WR_64`, `OP_WB`, `OP_WB_ZR`, `OP_IF_MODE_OR`, and `OP_IF_MODE_AND`.
  - `struct raw_op`, `struct op_read`, `struct op_write`, `struct op_arr_write`, `struct op_zero`, `struct op_if_mode`, and `union init_op` define the generated init-op stream consumed by `bnx2x_init_ops.h`.
  - `BLOCK_OPS_IDX(block, stage, end)` maps block/phase/start-or-end selectors into the init-op-offsets table.
- Init selectors:
  - Phases include `PHASE_COMMON`, per-port phases, and per-PF phases `PHASE_PF0` through `PHASE_PF7`.
  - Modes include ASIC/FPGA/EMUL, E2/E3/E3_A0/E3_B0, port count, single/multi-function variants, COS counts, and endian modes.
  - Blocks enumerate hardware units such as ATC, BRB1, CCM, CDU, CFC, CSDM, CSEM, DMAE, DORQ, HC, IGU, MISC, NIG, PBF, PGLUE_B, PRS, PXP/PXP2, QM, SRC, Storm memories, and MISC_AEU.
- Queue/COS helpers:
  - Queue constants include `BNX2X_ETH_Q`, `BNX2X_TOE_Q`, `BNX2X_TOE_ACK_Q`, `BNX2X_ISCSI_Q`, `BNX2X_ISCSI_ACK_Q`, and `BNX2X_FCOE_Q`.
  - `bnx2x_map_q_cos()` remaps a queue across VNICs by updating QM VOQ and command-queue bitmaps.
  - `bnx2x_dcb_config_qm()` maps FCoE, iSCSI, iSCSI ACK, and optionally network/TOE queues to COS values from `struct priority_cos`.
- Congestion management:
  - Constants such as `DEF_MIN_RATE`, `RS_PERIODIC_TIMEOUT_USEC`, `QM_ARB_BYTES`, `MIN_RES`, `MIN_ABOVE_THRESH`, `T_FAIR_COEF`, `FAIR_MEM`, `SAFC_TIMEOUT_USEC`, and `SDM_TICKS` drive CMNG calculations.
  - `bnx2x_init_max()`, `bnx2x_init_min()`, `bnx2x_init_fw_wrr()`, `bnx2x_init_safc()`, and `bnx2x_init_cmng()` populate `struct cmng_init` from `struct cmng_init_input`.
- ILT/SRC:
  - `struct ilt_line`, `struct ilt_client_info`, `struct bnx2x_ilt`, and client ids `ILT_CLIENT_CDU`, `ILT_CLIENT_QM`, `ILT_CLIENT_SRC`, and `ILT_CLIENT_TM` describe indirect lookup table allocation/init metadata.
  - `struct src_ent` is a 56-byte opaque SRC entry plus a `next` pointer for free-list chaining.
- Parity:
  - `bnx2x_blocks_parity_data[]` maps hardware blocks to parity mask/status-clear registers, enable masks, generation-specific valid masks, and names.
  - `mcp_attn_ctl_regs[]` maps MCP parity attention controls.
  - Inline helpers include `bnx2x_set_mcp_parity()`, `bnx2x_parity_reg_mask()`, `bnx2x_disable_blocks_parity()`, `bnx2x_clear_blocks_parity()`, and `bnx2x_enable_blocks_parity()`.

## Control Flow

- COS remapping:
  1. `bnx2x_map_q_cos()` reads the current queue-to-COS mapping.
  2. If it differs, it adjusts COS numbering for E3 B0 four-port port-1 mode.
  3. For each VNIC in the active port mode, it writes the queue's new VOQ index, clears the queue bit from the old COS bitmap, sets it in the new COS bitmap, and updates command-queue bits on pre-E3_B0 chips.
  4. `bnx2x_dcb_config_qm()` applies that operation to protocol queues based on DCB traffic-type COS assignments.
- CMNG setup:
  1. `bnx2x_init_cmng()` zeroes the output, copies flags, derives bytes/usec from `port_rate`, and calls the max-rate, min-rate, WRR, and SAFC helpers.
  2. Max-rate setup calculates per-VNIC quotas for the rate-shaping period.
  3. Min-rate and WRR setup calculate fairness timers, thresholds, upper bounds, and credit deltas, enforcing minimum credit above threshold.
- Parity handling:
  1. `bnx2x_parity_reg_mask()` picks the block valid-bit mask for E1, E1H, E2, or E3.
  2. Disable writes full valid masks to parity mask registers and disables MCP parity attentions.
  3. Clear resets SEM fast-memory parity, reads status-clear registers for logging, checks MCP latched bits, and writes the MCP latch-clear register.
  4. Enable writes `en_mask & reg_mask` to each block mask register and re-enables MCP attentions.

## Dependencies

- Requires `struct bnx2x`, register access helpers `REG_RD` and `REG_WR`, debug macro `DP`, chip/mode helpers such as `INIT_MODE_FLAGS`, `BP_PORT`, `CHIP_IS_E1`, `CHIP_IS_E1H`, `CHIP_IS_E2`, `CHIP_IS_E3`, and `MODE_E3_B0`.
- Uses QM, parity, SEM, MISC, PXP, NIG, IGU, and AEU register constants defined in register headers.
- Uses DCB/COS types and constants including `enum cos_mode`, `struct priority_cos`, `STATIC_COS`, and LLFC traffic-type indexes.
- CMNG helpers depend on firmware HSI structures `struct cmng_init_input`, `struct cmng_init`, `struct cmng_vnic`, and `struct cmng_struct_per_port`.
- ILT structures use `dma_addr_t`.

## Integration Points

- The generated initialization stream interpreted by `bnx2x_init_ops.h` uses `union init_op`, opcodes, phases, modes, and block ids from this file.
- DCB configuration calls `bnx2x_dcb_config_qm()` to update queue-to-COS hardware state.
- Port initialization uses `bnx2x_init_cmng()` to prepare congestion-management RAM data before writing it into firmware memory.
- ILT metadata is consumed by `bnx2x_init_ops.h` for allocation and hardware programming of CDU/QM/SRC/TM table lines.
- Error recovery, chip reset, and bring-up sequences use parity helpers to mask, clear, and enable parity attentions.

## Risks

- `BLOCK_OPS_IDX` appears in both this file and `bnx2x_init_ops.h`; divergent definitions would break generated init-op indexing.
- `op_arr_write` has endian-dependent 16-bit field order. Firmware init blobs must be produced for the target layout expected by the driver.
- `bnx2x_init_cmng()` divides by `input_data->port_rate`; callers must ensure a nonzero valid port rate.
- Queue/COS mapping assumes queue numbers, VNIC counts, and E3 B0 offsets match hardware mode. Wrong mode flags can corrupt QM mapping.
- Parity masks intentionally vary by chip generation. Enabling unsupported bits or masking required attentions can hide or create hardware error paths.

## Test/Build Signals

- Build coverage should ensure all referenced register constants, HSI CMNG structures, DCB types, and chip helper macros are visible before this header is included.
- Initialization smoke tests should confirm generated init operations can be indexed for every block/phase and that mode-conditional blocks select expected operations.
- DCB/COS tests should verify queue mappings in 2-port and 4-port modes, including E3 B0 port-1 COS offset behavior.
- CMNG tests should cover zero/nonzero VNIC minimums, COS WRR weights, rate-shaping quotas, and boundary rates.
- Parity testing should exercise disable-clear-enable sequencing and confirm logged status bits correspond to the active chip generation.
