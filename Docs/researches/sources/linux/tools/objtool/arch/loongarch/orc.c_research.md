# Research: sources/linux/tools/objtool/arch/loongarch/orc.c

## Purpose

`orc.c` converts generic LoongArch CFI state into architecture ORC unwind entries and writes those entries plus instruction-pointer relocations into objtool-generated ORC sections. It also provides a LoongArch-specific ORC dump formatter.

## Important APIs and Data Structures

- `init_orc_entry()` maps `struct cfi_state` to `struct orc_entry`.
- `write_orc_entry()` stores an ORC entry and creates the matching `.orc_unwind_ip` relocation with `elf_init_reloc_text_sym()`.
- `orc_print_dump()` renders LoongArch ORC fields for dump mode.
- Important fields include ORC `type`, `signal`, `sp_reg`, `sp_offset`, `fp_reg`, `fp_offset`, `ra_reg`, and `ra_offset`.

## Control Flow

`init_orc_entry()` zeroes the output, handles missing or undefined CFI by emitting `ORC_TYPE_UNDEFINED`, translates unwind hint types to ORC types, maps CFA base to SP or FP, then maps saved FP and RA locations from CFI bases to ORC register encodings. Unsupported bases are reported with instruction context.

`write_orc_entry()` copies the prepared entry into the ORC section at the requested index and initializes a text-symbol relocation for the corresponding instruction address.

## Dependencies

The file depends on LoongArch ORC constants from `asm/orc_types.h`, generic unwind hint values from `linux/objtool_types.h`, CFI register constants from LoongArch headers, and ELF relocation creation helpers.

## Integration Points

The shared ORC generator calls `init_orc_entry()` for validated instructions and then `write_orc_entry()` to materialize `.orc_unwind` and `.orc_unwind_ip`. `orc_dump()` calls `orc_print_dump()` when showing existing ORC metadata. The accepted CFI bases must align with stack operations emitted by `arch/loongarch/decode.c` and transformed by `check.c`.

## Risks

Only SP and FP CFA bases are accepted; any new valid LoongArch stack-base pattern requires ORC support here. FP and RA handling is limited to undefined, CFA-relative previous SP, or FP-relative locations. Missing byte swapping in LoongArch ORC writes is intentional only if the ORC data format and target endianness expectations match.

## Test and Build Signals

Signals include successful `objtool --orc` generation on LoongArch objects, valid relocations in `.orc_unwind_ip`, no "unknown CFA/FP/RA base reg" diagnostics for supported prologues and epilogues, and readable `--dump=orc` output showing SP/FP/RA unwind locations.
