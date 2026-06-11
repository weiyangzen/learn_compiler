# Research: sources/libabigail/src/abg-symtab-reader.h

Source group: `group-004740-73757cab160a`
Grouped report: `Docs/researches/groups/group-004740-73757cab160a_research.md`

## `sources/libabigail/src/abg-symtab-reader.h`
Purpose: declares the symbol-table reader API, filtering iterator, and range wrapper used to traverse `elf_symbol` collections with lazy filtering.

Important symbols/configuration: `symtab_filter` stores optional boolean criteria for functions, variables, public symbols, undefined symbols, and kernel-exported symbols. `symtab_iterator` subclasses the underlying `elf_symbols::const_iterator` and advances with `skip_to_next()`. `symtab` exposes `begin(filter)`, `end()`, name/address lookup APIs, undefined/exported-symbol queries, factory `load` overloads, and `update_main_symbol`. `filtered_symtab` is the range-for proxy.

Dependencies: pulls in `<gelf.h>`, `abg-cxx-compat.h` for `abg_compat::optional`, and `abg-ir.h` for `elf_symbol`, `elf_symbols`, `environment`, and related typedefs.

Integration role: this header defines the public-ish internal contract consumed by ELF readers and tests. The API is shaped around immutable post-construction usage, with symbol filtering done at iteration time rather than by materializing filtered containers.

Risks: `symtab_iterator` stores `const symtab_filter&`; safe usage depends on the filter outliving the iterator. `filtered_symtab` avoids that by owning a copy, but direct `begin(filter)` callers need to respect lifetime. `get_size()`-style APIs do not exist here, so callers rely on `has_symbols()` plus iteration/lookup.

Study notes: the core design is “precompute all symbol metadata once, filter cheaply later.” The header is worth reading together with the `.cc` file because most semantic guarantees, especially lookup-map behavior and suppression rules, are implemented there.
