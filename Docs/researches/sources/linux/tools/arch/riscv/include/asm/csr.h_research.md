# Research: sources/linux/tools/arch/riscv/include/asm/csr.h

## Purpose
This header defines RISC-V control and status register constants, status bits, interrupt and exception cause values, virtualization and AIA fields, and inline CSR access helpers for tools/kernel-style code.

## Important APIs/Data Structures
- Status bits include `SR_SIE`, `SR_MIE`, previous interrupt/privilege bits, `SR_SUM`, FS/VS/XS state masks, `SR_SD`, and 64-bit UXL fields.
- Address translation constants include SATP and HGATP PPN, mode, ASID/VMID masks and shifts, selected by `CONFIG_64BIT`.
- Interrupt and exception cause constants define supervisor, virtual-supervisor, machine, guest-page-fault, PMU overflow, and syscall causes.
- AIA and environment configuration fields include TOPI/TOPEI, ISELECT, HVICTL, ENVCFG, and SMSTATEEN bits.
- CSR numbers cover counters, supervisor, virtual-supervisor, hypervisor, machine, AIA, vector CSRs, and state-enable CSRs.
- Configuration aliases map `CSR_STATUS`, `CSR_IE`, `CSR_TVEC`, `SR_IE`, `RV_IRQ_*`, and related names to machine or supervisor mode depending on `CONFIG_RISCV_M_MODE`.
- Inline macros `csr_swap`, `csr_read`, `csr_write`, `csr_read_set`, `csr_set`, `csr_read_clear`, and `csr_clear` emit `csrrw`, `csrr`, `csrw`, `csrrs`, `csrs`, `csrrc`, and `csrc`.

## Control Flow
Compile-time branches select 32-bit versus 64-bit fields and machine-mode versus supervisor-mode aliases. Runtime macro flow is a single CSR instruction at each call site; read-modify helpers return the previous CSR value while set/clear-only helpers do not.

## Dependencies
It includes `<linux/bits.h>` for `BIT`, `GENMASK`, and constant helpers. CSR access macros require a RISC-V compiler/assembler and are omitted under `__ASSEMBLER__`.

## Integration Points
Low-level RISC-V code, perf/tooling helpers, trap handling, virtualization support, and feature probing use these constants and accessors.

## Risks
CSR numbers and field masks are architecture contracts. Misconfigured `CONFIG_64BIT` or `CONFIG_RISCV_M_MODE` changes aliases substantially. Inline CSR access has side effects and uses a memory clobber; callers must only access CSRs valid at the current privilege level.

## Test/Build Signals
Signals include successful RISC-V builds using CSR helpers, assembler acceptance of immediate CSR names, trap/interrupt tests matching cause values, and virtualization/AIA tests validating masks and aliases.
