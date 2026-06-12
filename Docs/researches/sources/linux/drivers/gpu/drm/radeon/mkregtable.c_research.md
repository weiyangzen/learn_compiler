# Research: sources/linux/drivers/gpu/drm/radeon/mkregtable.c

## Purpose

`mkregtable.c` is a small userspace utility that converts an authorization file containing register offsets into a generated C bitmap named `<gpu>_reg_safe_bm`. The bitmap marks which register dword slots are considered safe or unsafe for the GPU prefix described by the input file.

The file embeds a minimal Linux-style doubly linked list implementation so the tool can run in userspace without depending on kernel headers.

## Important APIs/Data Structures

- `offsetof()` and `container_of()` are local macro definitions used by the embedded list helpers.
- `struct list_head` plus `INIT_LIST_HEAD()`, `__list_add()`, `list_add_tail()`, `list_entry()`, and `list_for_each_entry()` provide append-only list storage and iteration.
- `struct offset` stores one parsed register offset and its list node.
- `struct table` owns the offset list, maximum offset, generated entry count, allocated bitmap array, and output GPU prefix.
- `offset_new()` allocates and initializes a parsed offset node.
- `table_offset_add()` appends an offset to the table list.
- `table_init()` initializes an empty table.
- `table_build()` allocates the bitmap, initializes all entries to `0xffffffff`, then toggles bits corresponding to parsed offsets.
- `table_print()` emits a C declaration named `static const unsigned <gpu_prefix>_reg_safe_bm[...]`.
- `parser_auth()` reads the authorization file, extracts the GPU name and last register from the first line, parses `0x... name` offset lines with POSIX regex, records offsets, tracks the maximum offset, and builds the bitmap.
- `main()` validates the command line, runs the parser, and prints the generated table to stdout.

## Control Flow

1. `main()` expects exactly one argument: the path to an auth file.
2. `table_init()` prepares the table.
3. `parser_auth()` compiles the regex, opens the file, reads the first line, and stores the GPU prefix plus the declared last-register value.
4. It reads each remaining line, applying the regex `(0x[0-9a-fA-F]*) *([_a-zA-Z0-9]*)`.
5. Matching lines contribute a parsed hexadecimal offset node and may update `offset_max`.
6. After file parsing, `offset_max` is raised to at least the declared last register.
7. `table_build()` computes `nentry = ((offset_max >> 2) + 31) / 32`, allocates the bitmap, initializes it to all ones, and XORs the bit for every parsed offset.
8. `table_print()` prints the bitmap in rows of up to four 32-bit hex constants.

## Dependencies

- Standard userspace headers: `<sys/types.h>`, `<stdlib.h>`, `<string.h>`, `<stdio.h>`, `<regex.h>`, and `<libgen.h>`.
- The tool relies on GNU C extensions through `typeof` in `container_of()`.
- Input files must have a first line with two tokens: GPU prefix and last register string. Later register lines must include a hexadecimal offset recognizable by the regex.
- There are no dependencies on the kernel build environment beyond C compiler support for the embedded list macros.

## Integration Points

- The generated output is C source text suitable for inclusion in Radeon register-safety tables.
- The `<gpu_prefix>_reg_safe_bm` naming convention ties the auth-file GPU prefix to code that expects a matching safe-register bitmap symbol.
- Auth files define the policy input; this utility only transforms offsets into a dense bitmap representation indexed by register dword number.
- The all-ones initialization plus XOR-per-offset behavior means listed offsets clear one bit from the default set, matching the expected safe/blocked polarity used by the surrounding register-check infrastructure.

## Risks

- Parsed `struct offset` nodes and `t->table` are not freed. This is acceptable for a short-lived generator but would be unsuitable as a long-running service.
- `regfree()` and `fclose()` are missed on some error paths.
- Duplicate offsets toggle the same bit twice, undoing the first occurrence. Input generation must avoid duplicates or the resulting bitmap polarity becomes wrong.
- `table_build()` does not validate that offsets are dword-aligned before using `offset >> 2`; unaligned offsets collapse to a dword slot.
- `gpu_name` is a fixed 10-byte global, so longer prefixes are truncated by `sscanf("%9s")`.
- `table_build()` can produce zero entries if the maximum register is too small; `table_print()` would still emit an array declaration with that size.
- The parser ignores nonmatching lines silently, so malformed auth entries can be dropped without a diagnostic.

## Test/Build Signals

- Build signal: compile the utility with a GNU-compatible C compiler and link against the standard C/POSIX regex library.
- Smoke-test signal: running `mkregtable <authfile>` should print one `static const unsigned <gpu>_reg_safe_bm[...]` declaration.
- Input-validation signal: malformed first lines, missing files, or regex compilation failure should produce stderr errors and nonzero exit paths.
- Regression-test signal: a tiny auth file with a known last register and known offsets should generate the expected bitmap size and bit toggles, including duplicate-offset behavior if that case is intentionally tested.
