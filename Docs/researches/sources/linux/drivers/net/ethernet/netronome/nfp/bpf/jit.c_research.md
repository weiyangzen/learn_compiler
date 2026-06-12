# Research: sources/linux/drivers/net/ethernet/netronome/nfp/bpf/jit.c

## Purpose
This file translates verifier-approved eBPF programs into NFP microengine instructions. It owns instruction emission, optimization passes, helper-call lowering, memory access lowering, branch/subprogram relocation, final program trimming, supported-opcode reporting, and per-vNIC relocation before loading firmware.

## Important APIs and Data Structures
Public APIs are `nfp_bpf_jit_prepare()`, `nfp_bpf_jit()`, `nfp_bpf_supported_opcode()`, `nfp_is_subprog_start()`, and `nfp_bpf_relo_for_vnic()`.

The translation input is `struct nfp_prog` with an ordered list of `struct nfp_insn_meta` from `main.h`. Each meta node contains the BPF instruction, verifier-derived pointer/range/call/map metadata, jump destination, generated instruction offset, flags, and optional second-part callback.

`instr_cb[256]` is the opcode dispatch table. It maps supported BPF ALU/ALU64 operations, endian conversion, loads/stores, atomics, branches, BPF-to-BPF calls, helper calls, and exits to lowering callbacks.

Relocations use `enum nfp_relo_type` stored in the scratch high byte (`OP_RELO_TYPE`) of generated branch/immediate instructions. Special relocations cover relative branches, normal/abort exits, next-packet target, helper addresses, callee register push/pop stubs, and immediate load-address fixups.

## Control Flow
`nfp_bpf_jit_prepare()` walks BPF jump/call instructions before verification translation, records jump destinations, marks jump targets, and marks pseudo-call targets as subprogram starts.

`nfp_bpf_jit()` replaces map pseudo pointers with firmware table ids or neutral map ids, runs optimization passes, translates all meta instructions, trims the allocation, and returns an error if any stage fails.

The optimizer removes redundant initial register setup, rewrites negative add/sub/jump immediates, removes masks/shifts after loads when NFP load semantics already provide the value shape, gathers load/store memcpy-like pairs into CPP memory copies, and builds packet-read cache ranges.

`nfp_translate()` emits intro code, walks each meta node, starts subprogram prologues, skips optimized instructions, dispatches through `instr_cb`, records offsets, emits TC or XDP outro code, emits optional callee-save push/pop stubs, pads for ustore prefetch, and fixes branches.

`nfp_bpf_relo_for_vnic()` duplicates the generated image and resolves relocation markers against a specific vNIC's BPF start/done addresses and program targets, returning the firmware-loadable image.

## Dependencies
The file depends heavily on `main.h` metadata, `nfp_asm.h` instruction encoders/bitfields, `nfp_net_ctrl.h` BPF configuration constants, Linux BPF opcode definitions, reciprocal division helpers, and verifier-populated metadata from `verifier.c`.

## Integration Points
`offload.c` allocates the output buffer, calls `nfp_bpf_jit()`, exposes the generated image to core BPF offload state, and later calls `nfp_bpf_relo_for_vnic()` during device load. `verifier.c` constrains helper/opcode/pointer/map use so JIT callbacks can assume supported shapes. `main.h` provides register conventions such as packet vector registers, static registers, relocation types, and skip flags.

## Risks
The JIT is correctness-critical: branch fixups, defer slots, subprogram return-address handling, stack pointer updates, and relocation markers must match NFP instruction semantics exactly. Unsupported verifier shapes must be rejected before JIT, or callbacks may emit wrong code. Map pointer replacement relies on paired `BPF_LD | BPF_IMM | BPF_DW` instructions and correct `dev_priv` map state. Optimizations must not remove instructions that are jump targets or change observable packet/map memory behavior. Program-length and ECC validity are checked late, so failed translation can occur after partial emission.

## Test/Build Signals
Build signals include complete `instr_cb` coverage for opcodes allowed by `verifier.c` and no `nfp_ustore_check_valid_no_ecc()` failures. Runtime tests should cover XDP and TC direct-action exits, helper calls, map access, map atomics, BPF-to-BPF calls with and without callee-saved registers, packet loads/stores, memcpy-like load/store gathering, branch-heavy programs, per-vNIC relocation, program length limits, and stack-limit enforcement through the offload path.
