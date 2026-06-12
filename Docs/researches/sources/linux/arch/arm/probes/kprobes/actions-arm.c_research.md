# Research: sources/linux/arch/arm/probes/kprobes/actions-arm.c

## Purpose
This file implements the ARM-state kprobe execution handlers used after decode has classified an instruction. The handlers either fully simulate control-flow-sensitive instructions or execute rewritten instructions out of line using a fixed scratch-register convention. It also publishes the ARM action dispatch table and checker array bundle consumed during probe preparation.

## Important APIs/Data Structures
- Emulation helpers such as `emulate_ldrdstrd()`, `emulate_ldr()`, and `emulate_str()` handle ARM load/store families with explicit PC and writeback fixups.
- Arithmetic/data-path helpers such as `emulate_rd12rn16rm0rs8_rwflags()` and related variants restore CPSR flag semantics around out-of-line execution.
- `kprobes_arm_actions[]` maps `PROBES_*` action IDs to either `handler` functions or custom `decoder` functions such as `kprobe_decode_ldmstm`.
- `kprobes_arm_checkers[]` aggregates `arm_stack_checker` and `arm_regs_checker` so decode can derive metadata alongside handler selection.
- The local `BLX(reg)` macro abstracts the call-out sequence for pre-ARMv6 and ARMv6+ toolchains/CPUs.

## Control Flow
Each handler starts from the original trapped register state in `struct pt_regs`. It decodes operand positions from the raw instruction, translates any PC operand to the architecturally visible PC value, loads the canonical scratch registers expected by the rewritten instruction slot, and branches to `asi->insn_fn`.

On return, the handler copies result values back into the original architectural registers and repairs state that cannot be represented directly in the out-of-line slot. Examples include:
- `load_write_pc()` and `alu_write_pc()` when the destination is PC.
- base-register writeback for load/store instructions.
- CPSR flag merge using `APSR_MASK` when the out-of-line instruction updated condition codes.

The file ends by exporting the `kprobes_arm_actions` lookup table used by the ARM decoder and the checker list that is fed back into `decode.c`.

## Dependencies
- ARM-specific decode enums and tables from `decode-arm.h`.
- Shared PC-write helpers and opcode conventions from `core.h` and `decode.h`.
- Stack and register metadata checkers from `checkers.h`.
- Linux `pt_regs` and kprobe interfaces.

## Integration Points
- `core.c` selects `kprobes_arm_actions` and `kprobes_arm_checkers` when preparing a non-Thumb probe.
- `decode.c` rewrites emulated instructions to the operand layout these helpers expect, especially the use of `r0`-`r3` scratch registers.
- `actions-common.c` handles the `PROBES_LDMSTM` custom decode path referenced in this action table.
- `opt-arm.c` depends indirectly on the `register_usage_flags` and `stack_space` metadata that these ARM actions share with the checker layer.

## Risks
- PC semantics are easy to get wrong. The file distinguishes `regs->ARM_pc + 4`, `regs->ARM_pc - 4 + str_pc_offset`, and other cases depending on whether the instruction reads or stores PC.
- Multi-register instructions like LDRD/STRD and long multiply families require paired register updates; wrong pairing would silently corrupt user state.
- Inline assembly clobber lists must stay consistent with the rewritten instruction ABI. Toolchain or calling-convention changes are high-risk here.
- The action table is index-driven; any mismatch between decode enums and table positions breaks probe execution.

## Test/Build Signals
- `test-arm.c` contains dedicated coverage for data-processing, load/store, multiply, branch, and other ARM instruction classes mapped here.
- `test-core.c` exercises actual kprobe registration and instruction simulation flows that eventually invoke these handlers.
- The Makefile disables KASAN for this object, signaling that the code is performance- and ABI-sensitive.
