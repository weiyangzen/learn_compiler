# Research: sources/linux/drivers/net/ethernet/netronome/nfp/bpf/verifier.c

## Purpose
This file implements NFP-specific BPF verifier hooks. It filters unsupported instructions/helpers/pointer uses, records metadata needed by the JIT, validates map atomic/endian constraints, computes subprogram stack requirements, and accepts limited verifier instruction optimizations by marking original metadata.

## Important APIs and Data Structures
Public hooks are `nfp_verify_insn()`, `nfp_bpf_finalize()`, `nfp_bpf_opt_replace_insn()`, `nfp_bpf_opt_remove_insns()`, and `nfp_bpf_goto_meta()`.

The main state is `struct nfp_prog` and `struct nfp_insn_meta`: verifier cursor, pointer types, helper arguments, ALU operand ranges, stack-frame/subprogram info, jump destinations, skip flags, and map-use metadata.

Helper validation uses firmware capability fields in `struct nfp_app_bpf`: adjust-head/tail support, helper addresses, random support, queue select support, and perf-event support.

Map validation uses `struct nfp_bpf_map::use_map[]` to track read/write/atomic counter usage per 4-byte value word and reject conflicting or unsafe atomic counter initialization.

## Control Flow
`nfp_verify_insn()` moves the metadata cursor to `insn_idx`, rejects unsupported opcodes or extended registers, and dispatches by instruction class: helper calls, exits, loads, stores, atomics, and ALU operations.

Helper-call checking validates firmware support and argument shapes. Map helpers require stack keys/values with constant aligned offsets. `xdp_adjust_head` records a possible single constant adjustment optimization. `perf_event_output` requires `BPF_F_CURRENT_CPU`, supports only selected pointer types for data, stores the fourth argument in metadata, and warns that offload behavior differs.

Pointer checking accepts context, stack, map-value, and packet pointers. Stack accesses must be constant and stable modulo 4. Map-value loads mark read use, direct stores are rejected, and atomics mark atomic-counter use.

ALU checking records verifier min/max ranges and rejects NFP-unsupported multiplication/division cases, especially values outside u32 range, variable divisors, and negative ALU64 immediates for unsupported shapes.

Finalize allocates subprogram info, assigns subprogram indexes and callee-saved register needs, imports kernel stack depths, accounts for return addresses and saved registers, computes total stack usage across call graph, checks firmware stack size, and records zero-extension flags from verifier aux data.

Verifier optimization callbacks support conditional-jump replacement with unconditional jumps and instruction removal by marking `FLAG_INSN_SKIP_VERIFIER_OPT`.

## Dependencies
The file depends on Linux BPF verifier internals (`bpf_verifier_env`, register states, subprogram info, stack states, aux data), TC return codes, NFP app/net state, firmware capability constants from `fw.h`, and JIT opcode/support helpers from `main.h`.

## Integration Points
`offload.c` registers these hooks in `nfp_bpf_dev_ops`. `jit.c` consumes all metadata recorded here: pointer types, packet cache eligibility, helper args, jump destinations, skip flags, zext flags, stack/subprogram sizes, and map-use classifications. `cmsg.c`/`offload.c` map operations depend on `use_map[]` safety decisions.

## Risks
The code reaches into verifier internals, so kernel verifier data-structure semantics are a compatibility risk. Reject paths must be conservative because JIT assumes accepted programs fit NFP hardware limits. Stack-depth computation walks pseudo-call graph and must match verifier recursion guarantees. Map atomic restrictions are subtle: non-zero updates and endian conversion must be caught before firmware counters are used. Some verifier hook return values are `-EINVAL` and others `-EOPNOTSUPP`; user-visible diagnostics rely on `pr_vlog()` messages.

## Test/Build Signals
Build signals include compatibility with current BPF verifier APIs and enum values checked by `BUILD_BUG_ON` for event-output type translation. Runtime tests should exercise unsupported opcode/helper rejection, stack and map argument validation, map atomic counter safety, queue select context writes, TC and XDP exit-state checks, ALU mul/div range rejection, BPF-to-BPF subprogram stack accounting, verifier optimization replace/remove behavior, and zext propagation to JIT.
