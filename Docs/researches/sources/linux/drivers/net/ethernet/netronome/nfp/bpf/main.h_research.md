# Research: sources/linux/drivers/net/ethernet/netronome/nfp/bpf/main.h

## Purpose
This header defines the shared state, register conventions, metadata, helper macros, and internal APIs for the NFP BPF offload implementation. It is the contract among app setup, control messages, verifier hooks, JIT translation, and device load/unload paths.

## Important APIs and Data Structures
`struct nfp_app_bpf` is the app-private object. It owns CCM state, the kernel BPF offload device, control-message element sizing/cache count, offloaded map list and limits, neutral-map rhashtable, ABI version, firmware helper addresses, and feature flags for random, queue select, adjust tail, and multi-entry messages.

`struct nfp_bpf_map` is per offloaded-map private state: firmware table id, cache state, list linkage, and a flexible `use_map[]` recording 4-byte word usage as unused/read/write/atomic plus non-zero update risk.

`struct nfp_bpf_neutral_map` tracks maps that are not device-offloaded but are referenced by offloaded programs, keyed by kernel map id with refcounting.

`struct nfp_insn_meta` wraps each BPF instruction with verifier/JIT metadata: pointer state, memcpy gathering, packet cache range, atomic constraints, jump destination, helper arguments, ALU ranges, generated offset, skip flags, subprogram index, and double-instruction callback.

`struct nfp_prog` is the JIT compilation unit: app pointer, generated machine code, stack size, verifier cursor, program type, exit/abort/call-stub targets, translation progress, map records, subprogram info, and instruction metadata list.

`struct nfp_bpf_vnic` is per-vNIC state for loaded TC program and firmware relocation offsets.

Inline helpers classify BPF opcodes (`is_mbpf_alu()`, `is_mbpf_load()`, `is_mbpf_jmp()`, `is_mbpf_store()`, `is_mbpf_atomic()`, helper/pseudo-call checks, and packet/classic variants). Register macros define static NFP register and packet-vector conventions used by the JIT.

## Control Flow
The header itself has only inline classification flow. Its definitions support this pipeline: offload prepare creates `nfp_prog`/`nfp_insn_meta`; verifier hooks annotate and validate metadata; finalization records stack/subprogram state; JIT emits NFP instructions; load relocates per vNIC; map control APIs manage firmware map state; receive handlers route CCM replies and events.

## Dependencies
It depends on Linux BPF verifier state, lists, rhashtable, skbuff/wait primitives, local `ccm.h`, `nfp_asm.h`, and BPF firmware ABI definitions from `fw.h`.

## Integration Points
`main.c` owns `struct nfp_app_bpf` lifecycle. `cmsg.c` uses map and app fields for firmware map operations. `offload.c` creates/frees `nfp_prog`, map private data, and device ops. `verifier.c` reads/writes `nfp_insn_meta` and `nfp_prog` fields. `jit.c` consumes opcode helpers, register macros, relocation definitions, and skip flags.

## Risks
This is a central internal ABI: field semantics must stay synchronized across verifier and JIT. Skip flags, jump-destination flags, subprogram flags, and packet-cache fields can silently change generated code if misused. Flexible map `use_map[]` sizing depends on value size rounded to 4-byte words. Register macros encode NFP architectural assumptions and are not self-validating.

## Test/Build Signals
Build signals include all users agreeing on prototypes and struct fields. Runtime signals include successful BPF prepare/finalize/JIT/load flows, correct map cache and atomic-endian behavior, BPF-to-BPF subprogram support, and absence of verifier/JIT warnings about missing metadata or unsupported opcodes.
