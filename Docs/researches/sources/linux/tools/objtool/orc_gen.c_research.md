# Research: sources/linux/tools/objtool/orc_gen.c

## Purpose
Generates ORC unwind metadata sections from objtool's checked instruction and CFI state.

## Important APIs/Data Structures
- `struct orc_list_entry` stores an ORC entry with the instruction section and offset it applies to.
- `orc_list_add()` appends deduplicated entries to a temporary list.
- `alt_group_len()` computes alternative-group byte length.
- `orc_create(struct objtool_file *file)` creates `.orc_unwind`, `.orc_unwind_ip`, and relocation data.

## Control Flow
`orc_create()` walks all text sections and their instructions. For normal instructions it converts CFI to ORC and skips duplicates. For alternative groups it walks byte-offset CFI entries in the group's flattened array. It adds undefined terminator entries at the end of non-empty sections, creates output sections if any entries exist, and writes entries through `write_orc_entry()`.

## Dependencies
Depends on `struct instruction`, `struct alt_group`, CFI state, ELF creation helpers, architecture ORC routines, and list utilities.

## Integration Points
Runs after objtool check has populated instruction CFI. The generated sections are consumed by the kernel unwinder and can be inspected by `orc_dump.c`.

## Risks
Alternative-group handling uses byte offsets and can misrepresent unwind state if CFI arrays are sparse or lengths are wrong. Duplicate suppression relies on raw `memcmp()` of `struct orc_entry`.

## Test/Build Signals
Successful generation creates `.orc_unwind` and `.orc_unwind_ip`; pre-existing `.orc_unwind` causes a warning and failure. Runtime unwind correctness and `objtool orc dump` are validation signals.
