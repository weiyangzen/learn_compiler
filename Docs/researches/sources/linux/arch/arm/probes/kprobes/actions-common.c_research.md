# Research: sources/linux/arch/arm/probes/kprobes/actions-common.c

## Purpose
This file contains shared kprobe handlers for block transfer instructions and generic out-of-line execution helpers that are reused across ARM decode paths. Its main job is to choose between fast emulation and slower software simulation for LDM/STM-style instructions.

## Important APIs/Data Structures
- `simulate_ldm1stm1()` performs software interpretation of single-address-space LDM/STM register-list transfers.
- `simulate_stm1_pc()` and `simulate_ldm1_pc()` handle the PC-special cases for store/load multiple operations.
- `emulate_generic_r0_12_noflags()`, `emulate_generic_r2_14_noflags()`, and `emulate_ldm_r3_15()` execute rewritten block transfers directly against slices of `pt_regs`.
- `kprobe_decode_ldmstm()` is the exported custom decoder that decides whether a block transfer can use a rewritten instruction slot or must fall back to software simulation.

## Control Flow
`kprobe_decode_ldmstm()` inspects the base register and register list. If the instruction only touches a register window that can be mapped contiguously onto the scratch layout expected by the generic emulators, it rewrites the instruction into `asi->insn[0]`, installs the appropriate emulation handler, and returns `INSN_GOOD`.

If the register set is not suitable for direct execution, it selects a simulator instead. Instructions involving PC in the reglist get special handlers to preserve PC load/store semantics, otherwise `simulate_ldm1stm1()` performs the transfer and optional base writeback in software.

## Dependencies
- ARM opcode marshaling helpers from `asm/opcodes.h`.
- Shared probe declarations from `core.h`.
- `str_pc_offset` and `load_write_pc()` behavior from the decoder support layer.

## Integration Points
- `actions-arm.c` exposes `kprobe_decode_ldmstm` through `kprobes_arm_actions[PROBES_LDMSTM]`.
- `actions-thumb.c` reuses `kprobe_decode_ldmstm()` and then repairs the halfword ordering for Thumb-2 instruction slots.
- Checker files classify stack usage for the same instruction family, which is important for optprobe eligibility and stack safety.

## Risks
- The fast-path decision is register-layout-sensitive. An incorrect window test could execute a rewritten instruction against the wrong `pt_regs` slice.
- Simulation of LDM/STM with writeback and PC interaction is architecture-sensitive and easy to mis-handle.
- `emulate_generic_r2_14_noflags()` and `emulate_ldm_r3_15()` pass shifted `pt_regs` pointers; that relies on the register array layout remaining stable.

## Test/Build Signals
- ARM and Thumb test generators both include block transfer coverage, which indirectly validates this shared file.
- `test-core.c` coverage accounting should catch missing decode paths for the block transfer tables that dispatch here.
