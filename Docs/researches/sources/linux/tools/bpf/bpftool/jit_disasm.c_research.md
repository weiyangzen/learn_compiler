# Research: sources/linux/tools/bpf/bpftool/jit_disasm.c

## Purpose
`jit_disasm.c` provides optional JIT image disassembly for bpftool program inspection. It abstracts over LLVM and libbfd disassembler backends and emits disassembled native instructions in plain text or JSON, optionally annotated with BTF line info and raw opcodes.

## Important APIs/Data Structures
- Public APIs declared in `main.h`: `disasm_init()` and `disasm_print_insn()`.
- LLVM backend uses `LLVMDisasmContextRef`, `LLVMCreateDisasm*()`, `LLVMDisasmInstruction()`, and a symbol callback that forces PC-relative address printing.
- libbfd backend uses `struct disassemble_info`, `bfd`, `disassembler_ftype`, `init_disassemble_info_compat()`, and `disassemble_init_for_target()`.
- `oper_count` tracks JSON disassembly operand emission so the final operand array can be closed or populated with null.
- Line info integration calls `btf_dump_linfo_json()` and `btf_dump_linfo_plain()` when `prog_linfo` is provided.

## Control Flow
`disasm_init()` initializes the selected backend: LLVM target info/MC/disassemblers or BFD. `disasm_print_insn()` rejects empty images, initializes a backend context for the requested architecture/options, starts a JSON array if needed, then loops over program counters. For each instruction it looks up line info, emits `pc`, disassembles one instruction, closes JSON operand state, optionally emits raw opcode bytes, advances by the backend's instruction length, and stops when the backend returns no progress or the image ends.

## Dependencies
Compilation depends on either `HAVE_LLVM_SUPPORT` or `HAVE_LIBBFD_SUPPORT`; otherwise `main.h` supplies inline stubs that report no support. The file depends on libbpf/BTF line-info structures, `json_writer.c`, and backend-specific LLVM-C or BFD/dis-asm compatibility headers. The BFD backend opens `/proc/self/exe` as a reference BFD object and may override architecture for offloaded images.

## Integration Points
Program-display code outside this subset calls `disasm_print_insn()` with JITed image bytes, architecture strings from helpers such as `ifindex_to_arch()`, BTF, and line-info objects. `main.c` reports whether LLVM/libbfd support was compiled in through `bpftool version`.

## Risks
Backend output tokenization for JSON is heuristic, especially operand splitting in the LLVM path and callback-based formatting in the BFD path. If a backend returns zero bytes consumed, the loop exits but still may have emitted a partial item. Architecture strings for offload disassembly must match backend expectations. BFD context setup depends on `/proc/self/exe`, which can fail in restricted environments.

## Test/Build Signals
Build signals are successful compilation with LLVM support, BFD support, or neither. Runtime signals include `bpftool prog dump jited` with and without JSON, with opcode output, with BTF line numbers, and with offloaded program architecture. JSON validation should ensure each instruction object has a `pc`, `operation`, `operands`, and optional `opcodes` array without malformed nesting.
