# Research: sources/linux/tools/perf/util/symbol.h

## Purpose
Declares perf's symbol model and public symbol/DSO loading API.

## Important APIs/data structures
Defines `struct symbol`, which stores rb-tree linkage, `[start,end)` range, name length, ELF type/binding bits, idle/ignore/inlined/annotation/IFUNC flags, architecture byte, and flexible-array name storage. Defines `struct ref_reloc_sym`, `struct kcore_extract`, `struct sdt_note`, SDT constants, symbol-name tag matching enums, and the `symbols__for_each_entry` iterator.

Declares DSO load/find/insert/delete functions, vmlinux/kallsyms loaders, build-id/debuglink/section helpers, symbol initialization, printing, symfs config, symsrc/BFD loading, PLT synthesis, demangling, rb-tree fixups, map reading, kcore copy/extract helpers, filter list setup, architecture hooks, SDT note helpers, and symbol argument validation.

## Control flow
The header itself has inline helpers for symbol size, symfs path joining, and retrieving private storage preceding a symbol allocation. Implementations in `symbol.c`, `symbol-elf.c`, `symbol-minimal.c`, and `symbol_fprintf.c` provide the actual behavior.

## Dependencies
Includes Linux integer, refcount, list/rbtree, stdio/errno, addr-location, path, `symbol_conf.h`, spark, util, and ELF/libelf headers depending on configuration.

## Integration points
Used broadly by perf map, DSO, annotation, reporting, synthetic event, and symbolization code. It is also the contract boundary for architecture-specific symbol behavior.

## Risks
`symbol__priv` assumes `symbol__new` allocated `symbol_conf.priv_size` bytes immediately before `struct symbol`; mismatched allocation or init order would corrupt memory. Many declarations are conditionally implemented depending on libelf/BFD support, so callers must handle degraded behavior.

## Test/build signals
Compile coverage should include libelf and no-libelf builds, annotation private storage enabled/disabled, and SDT helper availability. API tests should cover symbol allocation layout, rb-tree iteration, name matching, and DSO loading fallback behavior.
