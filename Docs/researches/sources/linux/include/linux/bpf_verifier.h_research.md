# Research: sources/linux/include/linux/bpf_verifier.h

## Purpose
This header defines the internal state model and helper APIs for the BPF verifier. It tracks register types and ranges, stack slots, references, call frames, explored states, instruction metadata, subprograms, liveness, control-flow analysis, kfunc metadata, logging, and verifier-to-fixup/JIT handoff.

## Important APIs and Data Structures
- Limits and buffers include `BPF_MAX_VAR_OFF`, `BPF_MAX_VAR_SIZ`, `TMP_STR_BUF_LEN`, `INSN_BUF_SIZE`, `BPF_MAX_SUBPROGS`, `MAX_USED_MAPS`, `MAX_USED_BTFS`, `MAX_PACKET_OFF`, and `MAX_KFUNC_DESCS`.
- `struct bpf_reg_state` models verifier knowledge about a register: base type, pointer/map/BTF/dynptr/iter metadata, tnum variable offset, signed/unsigned min/max bounds, id/ref id, frame number, subreg definition, and precision.
- `enum bpf_stack_slot_type`, `struct bpf_stack_state`, and `spis_t` model stack slot contents and stack liveness masks.
- `struct bpf_reference_state` tracks acquired references, locks, IRQ state, and allocation instruction indices.
- `struct bpf_func_state` models one call frame: registers, stack, callsite, callback state, subprogram number, and stack size.
- `struct bpf_verifier_state` captures a full path state, including frames, references, branch counts, locks, sleepability, history, DFS/SCC data, and loop/callback depth.
- `struct bpf_insn_aux_data` stores per-instruction verifier metadata such as pointer type, map pointer state, call imm, ALU limits, map index/off, BTF variables, jump tables, kptr metadata, speculation flags, zero-extension flags, callback flags, CFG SCC id, liveness, and constant-register info.
- `struct bpf_verifier_log` implements user/kernel verifier logging with truncation-window accounting.
- `struct bpf_subprog_info` stores subprogram boundaries, stack depth, callback/sleepability/tail-call flags, argument info, and private-stack mode.
- `struct bpf_verifier_env` is the top-level verifier invocation context, holding the program, ops, current state, explored states, used maps/BTFs, aux data, subprogram metadata, CFG arrays, backtracking state, log buffers, SCC info, and successor tables.
- Exported functions cover logging, offload verifier hooks, trampoline key computation, BTF info checks, attach-target validation, state copying/freeing, precision tracking, CFG/postorder/SCC computation, helper/kfunc metadata, stack liveness, verifier printing, and fixup/JIT phases.

## Control Flow
`bpf_check()` creates a verifier environment, initializes logging and per-instruction metadata, analyzes BTF and attach targets, discovers subprograms and CFG, then symbolically executes instructions through `bpf_verifier_state` branches. Register and stack states are updated per instruction, references and locks are tracked, precision backtracking marks values needed for safety, and explored states prune repeated paths. After verification, optimization/fixup functions remove dead code/nops, patch calls and context accesses, handle kfuncs, and JIT subprograms when applicable.

## Dependencies
The header depends on BPF core types, BTF, filter stack constants, and tristate numbers (`tnum`). It relies on definitions from `bpf.h` for register/argument/return type encodings and on many implementation functions from verifier, offload, CFG, liveness, and fixup code.

## Integration Points
It integrates BPF program loading, verifier ops for each program type, BTF/kfunc validation, map tracking, JIT and trampoline setup, program offload, logging to userspace, helper prototype resolution, CFG analysis, and BPF fixup passes.

## Risks
Verifier state is security-critical: incorrect range, pointer, reference, lock, or liveness tracking can allow unsafe programs or reject valid ones. Many bitfields and masks have fixed size assumptions guarded by static assertions. State pruning must be conservative around loops and callbacks. Endianness affects narrow stack accesses. Per-instruction aux metadata is reused across passes, so stale fields can cause incorrect fixups. Kfunc and BTF metadata must remain synchronized with JIT relocation.

## Test/Build Signals
Signals include the full BPF verifier selftest suite, kfunc tests, dynptr and iterator tests, stack liveness tests, loop and callback tests, precision/backtracking tests, offload verifier tests, JIT/fixup tests, logging tests, invalid program rejection tests, and all relevant configuration builds.
