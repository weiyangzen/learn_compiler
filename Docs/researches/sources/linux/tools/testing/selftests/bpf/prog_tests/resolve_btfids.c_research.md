# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/resolve_btfids.c

## Purpose
This test validates BTF ID list/set resolution for local and global BTF ID macros by comparing generated ID arrays against IDs resolved from the process BTF.

## Important APIs/data structures
- `struct symbol` maps symbol names/kinds to resolved BTF IDs.
- `test_symbols[]` lists typedefs, struct, union, and function symbols expected in BTF.
- Uses `BTF_ID_LIST`, `BTF_ID_LIST_GLOBAL`, and `BTF_SET_START/END` to create BTF ID data sections.
- `__resolve_symbol()` and `resolve_symbols()` walk BTF to populate expected IDs.

## Control flow
The test resolves BTF IDs for the named symbols, then compares local list, global list, and set contents against the resolved IDs. The inline assembly aligns the `.BTF_ids` section before the macro-generated data.

## Dependencies
Requires debug BTF for the test binary, libbpf BTF APIs, Linux BTF ID macros, and symbols/types present in the compiled unit.

## Integration points
This test bridges compile-time BTF ID macro expansion and runtime BTF lookup. It is not a BPF program execution test; it validates metadata resolution machinery used by BPF/kfunc infrastructure.

## Risks
Compiler/linker changes affecting local BTF emission or section layout can break resolution. Symbol names/kinds must remain unique enough for the resolver's first-match logic.

## Test/build signals
Pass requires successful BTF loading/resolution and exact matches between macro-generated ID arrays/sets and IDs found through libbpf BTF APIs.
