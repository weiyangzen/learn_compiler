# Research: sources/linux/tools/perf/util/llvm.h

## Purpose
`llvm.h` declares perf's optional LLVM integration surface for address-to-line lookup and symbol disassembly. It lets annotation and source-line code call LLVM-backed helpers without including LLVM headers directly.

## Important APIs/Data Structures
- `llvm__addr2line()` resolves a DSO-relative address to source file and line, with optional inline expansion into an `inline_node`.
- `symbol__disassemble_llvm()` asks the LLVM backend to disassemble a symbol into annotation state.
- Forward declarations keep dependencies on `struct annotate_args`, `struct dso`, `struct inline_node`, and `struct symbol` lightweight.

## Control Flow
The header owns no runtime flow. Callers pass a DSO name, address, symbol context, and annotation arguments into the implementation in `llvm.c`; the implementation decides whether LLVM support is compiled in and whether to return data or a fallback error.

## Dependencies
- Requires `stdbool.h` and `linux/types.h` for `bool` and `u64`.
- Depends on the implementation-side contracts of perf annotation, DSO, inline-node, and symbol objects.

## Integration Points
- Included by `llvm.c` and by perf components that prefer LLVM for source lookup or disassembly.
- Allows build configurations without LLVM support to keep a stable ABI inside perf's utility layer.

## Risks
- Function signatures expose mutable output pointers for file and line data; callers must respect ownership rules implemented in `llvm.c`.
- The declaration accepts several nullable contextual objects, but inline expansion and symbol creation require valid DSO/symbol/node combinations.

## Test/Build Signals
- Header should compile in C translation units without LLVM development headers.
- Link tests should confirm the declared functions are provided by `llvm.c` in all build configurations.
