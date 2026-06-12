# Research: sources/linux/drivers/net/ethernet/broadcom/bnx2_fw.h

## Purpose

This header supplies static register-layout descriptors for the on-chip processor cores used by the QLogic/Broadcom `bnx2` Ethernet driver. It does not contain firmware bytes or executable logic; instead it binds each embedded processor role to the register offsets and control values that the driver needs when halting, stepping, inspecting, or loading firmware state.

## Important APIs/Data Structures

- `cpu_reg_com`, `cpu_reg_cp`, `cpu_reg_rxp`, `cpu_reg_tpat`, and `cpu_reg_txp` are `static const struct cpu_reg` instances for the completion, command, receive, transmit patch-up, and transmit processors.
- Each descriptor records the processor control register (`mode`), halt and single-step values, state register and clear value, GPR base, event mask, program counter, instruction register, hardware breakpoint register, scratchpad base, and MIPS-view base.
- The constants referenced by the descriptors, such as `BNX2_COM_CPU_MODE`, `BNX2_CP_CPU_REG_FILE`, and `BNX2_TXP_SCRATCH`, are expected to come from the surrounding `bnx2` register-definition headers included before this file.

## Control Flow

This file has no functions and therefore no internal runtime control flow. The control flow is data-driven: code that manages `bnx2` firmware can select the descriptor for a target processor, then use the common `struct cpu_reg` fields to perform the same sequence of register operations across different embedded cores. The repeated initializer shape is the important behavioral contract: all five cores expose compatible operations through distinct register offsets.

## Dependencies

- Requires `struct cpu_reg` to be defined by the including translation unit or an earlier included header.
- Depends on `bnx2` hardware register macros for each processor block.
- Depends on the driver firmware-management code interpreting `state_value_clear = 0xffffff` and `mips_view_base = 0x8000000` consistently for all listed cores.

## Integration Points

- Integrates with `bnx2` firmware load/reset/debug helpers that operate over a generic `struct cpu_reg`.
- Connects firmware control code to specific hardware blocks: completion processor, command processor, RX processor, TX patch-up processor, and TX processor.
- Provides a compile-time mapping only; no object from this file is externally visible beyond translation units that include the header.

## Risks

- Any incorrect register constant in one initializer would redirect firmware-control operations to the wrong hardware location, with failures likely during device initialization or recovery.
- The five descriptors are structurally repetitive, so copy/paste mistakes are a realistic maintenance risk.
- Because these are `static const` definitions in a header, including the file in multiple translation units intentionally creates separate internal-linkage copies; changing linkage would risk duplicate symbols or unexpected sharing.

## Test/Build Signals

- Build signal: successful compilation requires all `BNX2_*` register macros and `struct cpu_reg` to be visible before this header is included.
- Runtime signal: successful firmware halt/load/start flows for all listed embedded processors indicate that the descriptor offsets match the chip register map.
- Diagnostic signal: firmware debug, panic dump, or recovery code should be able to read program counters, state registers, and scratchpad areas through these descriptors without bus errors or nonsensical values.
