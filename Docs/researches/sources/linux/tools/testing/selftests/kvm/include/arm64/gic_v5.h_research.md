# Research: sources/linux/tools/testing/selftests/kvm/include/arm64/gic_v5.h

## Purpose
This header defines GICv5 current-domain system instruction encodings, field masks, barrier instruction helpers, and simple guest helpers for enabling/disabling GICv5 CPU interrupt handling.

## Important APIs/Data Structures
- `GICV5_OP_GIC_*` and `GICV5_OP_GICR_*` macros encode GICv5 system instructions with `sys_insn()`.
- Field masks and extractors describe CDAFF, CDDI, CDDIS, CDEN, CDHM, CDPEND, CDPRI, CDRCFG, CDIA, and CDNMIA operands/results.
- `gicr_insn()` and `gic_insn()` wrap read/write sysreg operations for GICv5 instructions.
- `gicv5_ppi_priority_init()`, `gicv5_cpu_disable_interrupts()`, and `gicv5_cpu_enable_interrupts()` program guest CPU-interface state.

## Control Flow
The helper functions write PPI priority registers, clear PPI enable registers, set PCR priority, and toggle `ICC_CR0_EL1_EN`. `gicv5_ppi_priority_init()` writes the same default priority byte pattern to all PPI priority registers and ends with `isb()`.

## Dependencies
The header includes barrier/sysreg assembly headers, `linux/bitfield.h`, and `processor.h`. It depends on GICv5 sysreg names such as `SYS_ICC_PPI_PRIORITYR*`, `SYS_ICC_PPI_ENABLER*`, `SYS_ICC_PCR_EL1`, and `SYS_ICC_CR0_EL1`.

## Integration Points
`vgic_v5.c` uses the instruction wrappers to acknowledge and deactivate interrupts and the CPU-enable helper to initialize guest interrupt state. The barrier helpers `gsb_ack()` and `gsb_sys()` provide GIC synchronization instruction emission.

## Risks
The header defines non-static functions, so multiple inclusion in separate translation units would create duplicate definitions unless the build structure avoids that. Instruction encodings and field masks must track the GICv5 architecture; an encoding error would be difficult to diagnose at C level.

## Test/Build Signals
Build success requires assembler support for emitted instructions and all sysreg constants. Runtime validation currently comes from `vgic_v5.c` successfully using SW_PPI delivery and CDIA/CDDI/CDEOI flows.
