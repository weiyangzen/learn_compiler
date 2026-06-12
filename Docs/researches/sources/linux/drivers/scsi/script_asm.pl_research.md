# Research: sources/linux/drivers/scsi/script_asm.pl

## Purpose

This Perl script is a single-pass assembler for NCR/Symbios SCSI SCRIPTS programs. It reads assembler source from standard input and emits generated C header files containing a `u32 SCRIPT[]` array plus patch metadata, symbol definitions, entry points, external references, and an undef header for cleanup.

## Important APIs/Data Structures

- Command-line/options: Perl `-s` options such as `$prefix` and `$ncr7x0_family`; positional outputs default to `script.h` and `scriptu.h`.
- Encoding tables: `%scsi_phases`, `%operators`, and `%registers` map textual SCSI phases, ALU operators, and chip registers to instruction fields.
- Symbol state: `%symbol_values`, `%symbol_references`, `%forward`, and arrays `@entry`, `@label`, `@absolute`, `@relative`, `@external`.
- Code/listing state: `@code` stores 32-bit output words, `@list` preserves source comments by instruction address, and `$address` tracks the current word index.
- `patch()`: applies a value to a byte range inside a generated word.
- `parse_value()`: parses constants, symbols, absolute/relative references, records fixups, and patches code.
- `parse_conditional()`: parses IF/WHEN/NOT/phase/ATN/data/mask clauses for transfer-control instructions.

## Control Flow

After initializing encoding tables based on chip family, the script reads all source lines from STDIN. For each line it strips comments, handles labels and symbol declarations, and parses supported instructions such as `MOVE`, `SELECT`, `RESELECT`, `WAIT`, `SET`, `CLEAR`, `JUMP`, `CALL`, `INT`, `RETURN`, `INTFLY`, `DISCONNECT`, and `NOP`. It appends encoded words to `@code` and records references as they are encountered.

After parsing, it rejects undefined symbols, applies absolute and label fixups, validates relative reference ranges, and records label/external patch locations. Finally it writes the generated script header with the code array, absolute symbol use arrays, entry definitions, label patches, external patches, and metadata counts, while writing undef directives to the companion header.

## Dependencies

The script depends on Perl with `-s` option parsing and standard file I/O. Generated headers depend on C code providing `u32` and any referenced external symbols. It has no direct dependency on the kernel build system in the file itself, but it is designed to be invoked by driver build rules that assemble SCRIPTS sources.

## Integration Points

- Input language follows NCR SCRIPTS-like syntax with local extensions and omissions documented in comments.
- Output `script.h` integrates with C drivers by defining `SCRIPT[]`, `LABELPATCHES`, `EXTERNAL_PATCHES`, entry macros, and counts.
- Output `scriptu.h` integrates with code that includes multiple generated scripts by undefining generated macros.
- `$prefix` allows multiple generated arrays from the same assembler to coexist without symbol collisions.
- `$ncr7x0_family` changes legal operators and register maps for older NCR 7x0-family chips.

## Risks

- It is a single-pass assembler with manual regex parsing, so syntax edge cases can produce brittle diagnostics or incorrect encodings.
- `eval` is used for constants/expressions, which assumes trusted build inputs.
- Some documented NCR syntax is intentionally unimplemented, including PASS and some REL/data behavior.
- The script opens output paths directly and overwrites them.
- Several comparisons use older Perl idioms such as comparing to `undef`, which can be warning-prone.
- Generated C relies on downstream patch consumers interpreting label and external metadata exactly as emitted.

## Test/Build Signals

- A valid SCRIPTS source should produce both header files and no undefined-symbol diagnostics.
- Build signals include C compilation of the generated `SCRIPT[]`, patch arrays, and external references.
- Negative tests should cover duplicate symbols, illegal relative references, out-of-range relative jumps, unsupported instruction forms, and invalid register combinations.
- Comparing generated opcodes against known-good NCR/Symbios scripts is the strongest functional validation.
