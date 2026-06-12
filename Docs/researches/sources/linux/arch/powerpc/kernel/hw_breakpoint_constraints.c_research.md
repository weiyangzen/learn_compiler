# Research: sources/linux/arch/powerpc/kernel/hw_breakpoint_constraints.c

## Purpose
This file encapsulates the PowerPC watchpoint match logic that decides whether a trapped instruction/address pair really satisfies the programmed hardware breakpoint constraints. It also extracts decoded instruction details needed by the main breakpoint handler.

## Important APIs/data structures
- Range helpers: `dar_in_user_range`, `ea_user_range_overlaps`, `dar_in_hw_range`, `ea_hw_range_overlaps`.
- Constraint checker: `wp_check_constraints`.
- Instruction decoder bridge: `wp_get_instr_detail`.
- Internal policy helper: `check_dawrx_constraints`.
- Key data inputs: `struct arch_hw_breakpoint`, `struct pt_regs`, decoded `ppc_inst_t`, instruction `type`, access `size`, and effective address `ea`.

## Control flow
- `wp_get_instr_detail` safely fetches the trapped instruction from userspace if needed, calls `analyse_instr`, and normalizes type/size/effective address, including cacheline or VMX alignment adjustments.
- `wp_check_constraints` first handles the 8xx special case, where only one breakpoint exists and range checking is simplified.
- For newer CPUs, it distinguishes between:
  - missing instruction decode (`instr == 0`),
  - unknown instruction type,
  - direct overlap with the user-programmed range,
  - overlap only with the hardware-expanded range.
- `check_dawrx_constraints` then filters matches by read/write type and privilege (kernel vs user).
- Hardware-expanded overlap can still return true, but marks `HW_BRK_TYPE_EXTRANEOUS_IRQ` to indicate a hardware false-positive that software accepted as associated with the programmed range.

## Dependencies
- Breakpoint definitions from `asm/hw_breakpoint.h`.
- Instruction decode support from `asm/sstep.h`.
- Cacheline sizing from `asm/cache.h`.
- Safe instruction fetch via `__get_user_instr`.

## Integration points
- Called directly from `hw_breakpoint_handler` in `hw_breakpoint.c`.
- Shares `struct arch_hw_breakpoint` state, including mutation of the `type` flags to mark extraneous IRQs.
- Relies on the PowerPC instruction analysis layer for semantic decode.

## Risks
- False-positive/false-negative behavior depends on precise overlap arithmetic between user-requested and hardware-expanded watchpoint ranges.
- CPU-generation differences around quadword handling and DAWR semantics are concentrated here.
- Instruction fetch failures silently reduce information and push the caller into conservative behavior.

## Test/build signals
- Runtime validation depends on correct handling of load/store/cacheop/vector cases and on reproducing hardware-expanded false positives.
- The 8xx, pre-ARCH_31, and ARCH_31+ paths are materially different and each need hardware coverage.
- No standalone tests are defined in this file.
