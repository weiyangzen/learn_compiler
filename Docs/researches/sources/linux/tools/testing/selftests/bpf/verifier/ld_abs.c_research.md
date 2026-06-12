# Research: sources/linux/tools/testing/selftests/bpf/verifier/ld_abs.c

## Purpose
This file tests legacy absolute and indirect packet loads (`BPF_LD_ABS`/`BPF_LD_IND`) and their interaction with calling conventions, skb helpers, division, VLAN changes, and jump layout.

## Important APIs/Data Structures
The cases use `BPF_LD_ABS`, `BPF_LD_IND`, `BPF_FUNC_skb_vlan_push`, `BPF_PROG_TYPE_SCHED_CLS`, `.fill_helper = bpf_fill_ld_abs_vlan_push_pop`, `.fill_helper = bpf_fill_jump_around_ld_abs`, `.retval`, and invalid opcode expectations.

## Control Flow
Calling-convention tests save context in `r6`, overwrite registers, perform `ld_abs`, and check which registers are invalidated or preserved. Other cases combine absolute loads with skb VLAN helper calls, division/modulo arithmetic, and generated programs that jump around absolute-load instructions.

## Dependencies
The file depends on skb packet access semantics, scheduler-classifier program type, helper prototypes, and fill helpers for generated VLAN/jump cases.

## Integration Points
It integrates legacy packet load instructions with modern verifier register invalidation, helper side effects, packet data reload behavior, and JIT/interpreter execution.

## Risks
`ld_abs` has special calling convention side effects; changes to clobber sets can break tests. Generated fill-helper cases are only referenced here, so debugging may require following the helper implementation elsewhere.

## Test/Build Signals
Expected signals include rejections for clobbered `R1` through `R5`, acceptance for `R7`, invalid `BPF_DW` absolute/indirect loads rejected with `unknown opcode`, and accepted SCHED_CLS cases with return values such as `42`, `256`, `10`, `0xbef`, and `10`.
