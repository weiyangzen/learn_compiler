# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/t4_regs.h

## Purpose

`t4_regs.h` is the register map and bitfield macro header for Chelsio T4/T5/T6 adapter blocks used by cxgb4. It defines base addresses, per-PF/per-port/per-memory-instance address helpers, register offsets, interrupt-cause bits, status fields, and shift/mask/value helpers. It contains no functions or structs; its job is to make register reads and writes in other code use named hardware contracts instead of raw constants.

## Important APIs/Data Structures

- Address helper macros include `MYPF_REG()`, `PF_REG()`, `PORT_REG()`, `EDC_REG()`, `PCIE_MEM_ACCESS_REG()`, `PCIE_MAILBOX_REG()`, `MC_BIST_STATUS_REG()`, `EDC_BIST_STATUS_REG()`, `PCIE_FW_REG()`, `T5_PORT_REG()`, `MC_REG()`, and `EDC_T5_REG()`.
- SGE register definitions cover kernel/user doorbells, GTS, control registers, context commands/data, host page size, queue-per-page settings, free-list buffer sizes, congestion manager control, timestamps, DBFIFO/DBVFIFO status, interrupt causes, and statistics.
- PCIe definitions cover PF configuration, expansion ROM offset, interrupt causes, nonfatal errors, config-space access, memory-window base/offset, firmware registers, and PCIe core status bits.
- Memory and adapter blocks include MC, EDC, MA, CIM, TP, ULP_TX, ULP_RX, PM_RX, PM_TX, MPS, MAC/XGMAC, CPL switch, SMB, SF, PL, LE_DB, and NCSI register areas.
- Bitfield naming follows a consistent pattern: `_A` for register addresses, `_S` for shift, `_M` for mask, `_V(x)` for encoding values, `_G(x)` for extracting values, and `_F` for single-bit flags.
- Interrupt cause bits are heavily represented for SGE, PCIE, MC/EDC, MA, CIM, TP, ULP, PM, MPS, CPL, SMB, PL, LE_DB, and NCSI blocks.
- Generation-specific definitions are embedded where encodings differ, such as T5/T6 DBVFIFO sizing, T5 port stride, T6 RSS/hash/filter fields, and T6-specific source PF and compressed Rx error fields.

## Control Flow

There is no runtime control flow in the header. The operational pattern in callers is:

1. Compute a register address from a base, stride, or fixed `_A` macro.
2. Read or write that register through adapter MMIO helpers.
3. Encode fields with `_V()` and flags with `_F` before writing.
4. Decode status or hardware-provided values with `_G()` and masks after reading.
5. Poll busy bits such as `BUSY_F`, `SF_BUSY_F`, or debug-access busy flags in caller code when required by hardware sequencing.

## Dependencies

This file has no include directives and expects to be used in C preprocessor context with standard integer arithmetic. It depends on the driver using suitable unsigned-width values when shifting high bits. Some macros use `U` suffixed masks; callers must still avoid overflowing narrow temporary types.

## Integration Points

`t4_regs.h` is used by low-level cxgb4 hardware access code that initializes the adapter, configures SGE queues, handles interrupts, accesses PCIe memory windows and mailboxes, reads firmware registers, configures TP/RSS/filter tables, collects debug traces/statistics, handles memory-controller and parity errors, and programs port/MAC/PL state. It complements `t4_values.h`, which supplies named modal values for many fields, and `t4_hw.h`, which supplies queue and hardware size constants.

## Risks

- Register offsets and bit positions are hardware ABI. A wrong address or field shift can program the wrong block or silently corrupt adapter state.
- Many generic field macro names are reused across unrelated registers, such as `BUSY`, `OP`, `ADDRESS`, `PF`, and interrupt bit names. Include-order and caller context matter.
- Some register definitions are repeated, for example `SGE_DOORBELL_CONTROL_A` and `SGE_CTXT_CMD_A`; duplicates are harmless only while values remain identical.
- T4/T5/T6 differences are interleaved. Callers must choose generation-specific macros and interpret fields according to the detected chip.
- `_V(x)` macros generally do not mask input values. Passing oversized values can leak bits into adjacent fields.
- Because the file has no type safety, accidental signed shifts or 32-bit temporaries in caller expressions can cause bad values for high-bit fields.

## Test/Build Signals

Compilation mainly validates macro names used by callers; it cannot prove register correctness. Hardware validation signals include successful probe, firmware mailbox access, SGE queue creation, interrupt enable/handling, link bring-up, RSS/filter programming, flash access, memory-window reads, and debug-dump collection. Failure modes include timeout polling busy bits, unhandled interrupt causes, parity/ECC errors, queue stalls, broken Tx/Rx, or invalid adapter revision/source-PF decoding.
