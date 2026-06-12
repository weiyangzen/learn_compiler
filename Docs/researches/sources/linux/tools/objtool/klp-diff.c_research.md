# Research: sources/linux/tools/objtool/klp-diff.c

## Purpose
Implements `objtool klp diff`, which compares an original and patched object, identifies changed or added functions by checksum, and emits a reduced livepatch object containing changed code, required data, special-section entries, and intermediate livepatch metadata.

## Important APIs/Data Structures
- `struct elfs` groups original, patched, and output ELF handles plus module name.
- `struct export` records `Module.symvers` exports for relocation decisions.
- Symbol relation fields `twin`, `clone`, `changed`, and `included` drive correlation and cloning.
- Key stages include `read_exports()`, `read_sym_checksums()`, `correlate_symbols()`, `mark_changed_functions()`, `clone_symbol()`, `clone_reloc()`, `clone_special_sections()`, `create_klp_sections()`, and `copy_import_ns()`.

## Control Flow
The command parses options, opens original and patched objects, reads export and checksum data, correlates symbols, marks changed/new functions, creates the output ELF, synthesizes fake symbols for special-section entries, clones included functions and dependencies, extracts relevant special sections, writes `.init.klp_objects`/`.init.klp_funcs`, copies namespace imports, writes, and closes the output. If no functions changed, it exits successfully without producing a patch object.

## Dependencies
Depends on objtool ELF/warn/util/KLP APIs, architecture relocation helpers, `Module.symvers`, livepatch external structures, objtool checksum sections, Linux string/hash/alignment helpers, and architecture special-section definitions.

## Integration Points
This is the first livepatch object-generation step before module link and `klp-post-link`. It consumes `.discard.sym_checksum` emitted by checksum-enabled objtool and produces intermediate sections consumed by module init code and post-link conversion.

## Risks
Symbol correlation is heuristic for locals and demangled LLVM names; duplicate candidates fail the diff. Relocation conversion must distinguish section-symbol and real-symbol references correctly. Static branch/call entries referencing module keys are restricted. KLP symbol names and `sympos` disambiguation are ABI-sensitive.

## Test/Build Signals
Expected output includes printed `new function`/`changed function` lines and generated KLP sections. Common failures are missing `.discard.sym_checksum`, malformed `Module.symvers`, FILE symbol mismatches, unsupported static branch/call keys, and ELF write errors.
