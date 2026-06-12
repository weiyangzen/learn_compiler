# Research: sources/linux/scripts/verify_builtin_ranges.awk

## Purpose

`verify_builtin_ranges.awk` validates that `modules.builtin.ranges` correctly maps kernel symbol address ranges to built-in module names. It cross-checks the generated ranges against `System.map`, `modules.builtin`, `vmlinux.map`, and `vmlinux.o.map`.

## Important APIs and Data Structures

- `get_module_info(fn)` maps an object file to one or more module names by reading the corresponding `.cmd` file and extracting `DKBUILD_MODFILE` or `RUST_MODFILE`.
- `addr2val(val)` converts kernel hex addresses to AWK numbers, stripping high digits for 64-bit addresses to avoid integer overflow because all addresses are expected in the same region.
- Arrays include `ranges[]`, `sym2mod[]`, `mods[]`, `omod[]`, and `sect_addend[]`.
- Counters `matches`, `mod_matches`, `mismatches`, `missing`, and `total` drive the final verification report.
- `map_is_lld` normalizes LLVM lld linker map records into GNU ld-like records.

## Control Flow

The `BEGIN` block validates that five input files were supplied. `ARGIND == 1` stores range records. `ARGIND == 2` walks `System.map`, consumes range records, accounts for section-base markers, and builds `sym2mod[address-name]`. `ARGIND == 3` records valid built-in module names from `modules.builtin`. `ARGIND >= 4` parses linker maps, normalizes lld records, tracks active sections, derives per-object module ownership, and compares symbol annotations against the range-derived `sym2mod` table. `END` prints percentages and exits with failure when mismatches or missing annotations were found.

## Dependencies

The script requires GNU awk features such as `ARGIND` and `strtonum()`. It depends on the exact textual formats of `modules.builtin.ranges`, `System.map`, `modules.builtin`, GNU ld or lld map files, and kernel-generated `.cmd` files beside objects. It also assumes object/module names can be normalized by stripping paths and converting dashes to underscores.

## Integration Points

It is part of kernel build verification for built-in module address metadata. Its inputs are products of the kernel link and module metadata generation flow, and its failure status can gate or flag bad `modules.builtin.ranges` generation.

## Risks

The parser contains many format assumptions for linker maps and `.cmd` files. Linker output changes, new section patterns, archives outside expected forms, or unusual object-to-module mappings can cause false mismatches. `addr2val()` relies on all relevant addresses being in the same memory region. Missing `.cmd` files cause an explicit fatal error with guidance for `O=<objdir>` builds.

## Test and Build Signals

Good output reports nonzero totals, high correct-match counts, zero mismatches, zero missing symbols, and exit status 0. Failures print individual symbol discrepancies such as "should be in" or "should NOT be" and exit 1. Syntax/input errors and unreadable `.cmd` files exit early.
