# Research: sources/linux/tools/perf/util/llvm.c

## Purpose
`llvm.c` provides optional LLVM-backed source-line lookup and instruction disassembly for perf annotation. When `HAVE_LIBLLVM_SUPPORT` is enabled it bridges perf symbols, DSOs, inline-frame metadata, and LLVM's C disassembler API; otherwise the public functions fail cleanly so callers can fall back to other mechanisms.

## Important APIs/Data Structures
- `llvm__addr2line()` resolves a DSO address to file and line information, and optionally expands inline frames into an `inline_node`.
- `symbol__disassemble_llvm()` disassembles a `struct symbol` from a DSO into annotation lines.
- `struct symbol_lookup_storage` records branch and PC-relative load targets observed through LLVM's symbol lookup callback.
- `free_llvm_inline_frames()` releases filename/function strings returned by the LLVM helper layer.

## Control Flow
`llvm__addr2line()` calls `llvm_addr2line()` and, when inline unwinding is requested and frames are returned, converts each LLVM frame into perf inline symbols and source-line strings before appending them to the caller's inline list.

`symbol__disassemble_llvm()` rejects use when the user selected an explicit objdump path, reads the symbol bytes through `dso__read_symbol()`, initializes LLVM targets once, creates an architecture-specific disassembler, and emits an initial function label. It then loops over the code buffer, disassembles each instruction, appends branch/data annotations when the LLVM callback captured a target, resolves source file/line for the program counter, and appends each `disasm_line` into the symbol annotation source.

## Dependencies
- Internal perf annotation, DSO, map, namespace, source-line, and symbol helpers.
- `llvm-c-helpers.h` and LLVM C disassembler/target APIs under `HAVE_LIBLLVM_SUPPORT`.
- ELF machine IDs through `args->arch`, plus perf-specific architecture helpers such as `arch__is_x86()`.

## Integration Points
- Feeds the annotation subsystem used by perf report/annotate.
- Shares address conversion rules with `map.c` through `map__rip_2objdump()`.
- Uses `dso__read_symbol()`, `llvm_name_for_code()`, and `llvm_name_for_data()` to connect decoded instructions back to code and data symbols.
- Cooperates with inline source display through `new_inline_sym()`, `srcline_from_fileline()`, and `inline_list__append()`.

## Risks
- The fallback path returns `-1`; callers must retain non-LLVM paths.
- LLVM target triplets and features are synthesized from perf's architecture data, so unsupported or mismatched architecture strings can prevent disassembly.
- `symbol_lookup_storage` is reused per instruction and must be reset before each `LLVMDisasmInstruction()` call.
- The code treats LLVM-disassembler zero-length output as fatal and abandons the annotation.

## Test/Build Signals
- Builds must pass both with and without `HAVE_LIBLLVM_SUPPORT`.
- Annotation tests should show LLVM disassembly only when no explicit objdump path is configured.
- Inline source tests should verify multiple inline frames are appended and freed without leaks.
- Architecture coverage should include x86 Intel syntax and at least one non-x86 `LLVMCreateDisasmCPUFeatures()` path.
