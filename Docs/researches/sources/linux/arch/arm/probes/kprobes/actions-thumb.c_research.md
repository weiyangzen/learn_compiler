# Research: sources/linux/arch/arm/probes/kprobes/actions-thumb.c

## Purpose
This file implements the Thumb-side execution layer for ARM kprobes. It covers both 16-bit Thumb and 32-bit Thumb-2 instructions, supplying simulation handlers for control-flow-heavy instructions, emulation helpers for rewritten data-path/load-store instructions, and the dispatch tables that tie Thumb decode actions to concrete runtime behavior.

## Important APIs/Data Structures
- Thumb-2 simulators include `t32_simulate_table_branch()`, `t32_simulate_cond_branch()`, `t32_simulate_branch()`, `t32_simulate_ldr_literal()`, and `t32_simulate_mrs()`.
- Thumb-2 decoders `t32_decode_cond_branch()` and `t32_decode_ldmstm()` customize condition handling and reuse the shared LDM/STM decoder.
- Thumb-2 emulators such as `t32_emulate_ldrdstrd()`, `t32_emulate_ldrstr()`, and `t32_emulate_rd8rn16rm0_rwflags()` execute rewritten wide instructions and repair architectural side effects.
- Thumb-1 handlers cover `t16_simulate_bxblx()`, literal/SP-relative loads and stores, IT-state updates, branch decoders, high-register operations, PUSH/POP, and low-register arithmetic emulation.
- `kprobes_t16_actions[]` and `kprobes_t32_actions[]` are the public action dispatch tables.
- `kprobes_t16_checkers[]` and `kprobes_t32_checkers[]` attach the Thumb stack checker arrays.

## Control Flow
Decode selects either the 16-bit or 32-bit action table depending on whether the trapped Thumb instruction is narrow or wide. Many control-flow instructions bypass instruction slots and are handled by direct simulation routines that update `ARM_pc`, `ARM_lr`, CPSR IT bits, or mode state.

For emulated instructions, handlers decode operand fields, load canonical scratch registers, branch to `asi->insn_fn`, then copy back register results and merge APSR flags if needed. The Thumb-2 LDM/STM path is special: it delegates to the common ARM decoder, then rewrites the generated ARM slot encoding into Thumb halfword order.

The Thumb-1 section also carries special decoders for IT, high-register operations, PUSH, and POP because those instruction forms do not map cleanly onto the generic ARM emulation ABI.

## Dependencies
- Thumb decode metadata from `decode-thumb.h`.
- Shared kprobe support from `core.h`.
- Stack checker declarations from `checkers.h`.
- Shared condition-code helpers and PC-write semantics from the decoder support layer.

## Integration Points
- `core.c` chooses `kprobes_t16_actions` or `kprobes_t32_actions` when preparing probes on Thumb2 kernels.
- `checkers-thumb.c` provides the stack metadata arrays exported here through `kprobes_t16_checkers` and `kprobes_t32_checkers`.
- `actions-common.c` contributes the shared `kprobe_decode_ldmstm()` path reused by `t32_decode_ldmstm()`.
- `test-thumb.c` is the primary behavioral test source for the handlers in this file.

## Risks
- Thumb control-flow encodings are compact and irregular. Branch offset extraction, IT-state updates, and interworking transitions are all error-prone.
- The 16-bit and 32-bit paths share concepts but not encodings; confusing field positions would break probes silently.
- PUSH/POP emulation rewrites instructions into synthetic Thumb-2 block transfers and depends on a carefully chosen temporary register convention.
- The Thumb-2 LDM/STM repair step assumes the common ARM decoder emitted a slot instruction in ARM word order and then swaps it into Thumb halfwords correctly.

## Test/Build Signals
- `test-thumb.c` is organized into many `TEST_GROUP` sections for narrow Thumb, Thumb-2, IT block behavior, load/store, branches, SIMD-related encodings, and multiply families that map directly to this file’s handlers.
- `test-core.c` checks probe execution results across IT-state scenarios and conditional execution cases, which is especially relevant to this file.
