# Research: sources/linux/kernel/bpf/disasm.c

## Purpose

This file formats BPF instructions into human-readable disassembly. It provides helper/function name resolution, opcode string tables, and the central `print_bpf_insn()` routine used by verifier logs, debugging, and dump paths that need stable textual instruction rendering.

## Important APIs/data structures

- `func_id_str[]` maps `BPF_FUNC_*` helper IDs to `bpf_*` names via `__BPF_FUNC_MAPPER`.
- `func_id_name()` returns a helper name or `"unknown"`.
- Exported string tables include `bpf_class_string[8]` and `bpf_alu_string[16]`.
- Local string tables describe signed ALU ops, sign-extending move suffixes, atomic operations, load/store sizes, signed load sizes, and jump predicates.
- `print_bpf_insn()` consumes `struct bpf_insn_cbs`, one instruction, and an `allow_ptr_leaks` flag.

## Control flow

Helper name lookup first handles ordinary helper calls where `src_reg == 0` and `imm` is a known helper ID. If that fails, callback `cb_call` can supply custom names for kfuncs or other call sites. Pseudo calls print relative offsets, while pseudo kfunc calls print a generic kernel-function placeholder.

Immediate formatting uses callback `cb_imm` when present and otherwise prints a hexadecimal 64-bit immediate. For `ldimm64`, pointer-like pseudo sources are redacted to zero unless `allow_ptr_leaks` is true.

`print_bpf_insn()` switches on `BPF_CLASS(code)`. It handles ALU/ALU64 operations including endian conversion, bswap, negation, address-space casts, per-CPU address moves, signed div/mod markers, and sign-extending moves. Store/load classes format memory, signed memory, atomics, acquire/release operations, ABS/IND packet loads, and 64-bit immediates. Jump classes format helper calls, subprogram calls, absolute/long jumps, indirect jumps, conditional jumps, `may_goto`, and exits. Unknown or inconsistent encodings print `BUG_*` markers.

## Dependencies

The file depends on instruction encoding macros and helper ID definitions from `linux/bpf.h`, plus callback types declared in `disasm.h`. It uses standard kernel formatting helpers such as `snprintf()` and `strcpy()`.

## Integration points

`disasm.h` exposes the callback contract and string tables. Callers provide `cb_print` and optional reverse mapping callbacks to direct output into verifier logs, seq files, or user-visible dumps. The verifier and JIT-related code can rely on the same formatting for patched instructions, including newer internal opcodes such as `BPF_ADDR_SPACE_CAST`, `BPF_PROBE_MEM*`, `BPF_LOAD_ACQ`, and `BPF_STORE_REL`.

## Risks

The disassembler must track BPF ISA changes. Missing string table entries or unhandled opcode modes can produce confusing `BUG_*` output even for valid new instructions. Redaction depends on recognizing pointer-like `ldimm64` pseudo sources. The function assumes callbacks are valid, especially `cb_print`; callers must supply a safe printer.

## Test/build signals

Build signals include successful compilation against current BPF opcode/helper definitions and the `BUILD_BUG_ON` helper array size check. Tests should exercise ALU32/ALU64, signed div/mod, MOVSX, address-space cast, per-CPU moves, atomics, acquire/release, ABS/IND loads, `ldimm64` redaction, helper calls, pseudo calls, pseudo kfunc calls, long jumps, `may_goto`, and callback-based call/immediate names.
