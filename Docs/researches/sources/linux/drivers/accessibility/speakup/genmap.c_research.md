# Research: sources/linux/drivers/accessibility/speakup/genmap.c

## Purpose
This host-side utility converts the textual `speakupmap.map` key binding description into a compact numeric table that the Speakup runtime can compile into `speakupmap.h`. It is part of the keymap generation pipeline, not kernel runtime code.

## Important APIs/Data Structures
- `struct st_key_init` carries initial key metadata used to seed the parser.
- `key_data[MAXKEYVAL][16]` stores per-key, per-shift-state Speakup function assignments.
- `shift_table[17]`, `max_states`, `map_ver`, and `flags` define the generated table metadata.
- Main helpers:
  - `get_shift_value(int state)`
  - `main(int argc, char *argv[])`
- Relies on parser utilities from `utils.h`, plus generated declarations from `mapdata.h`.

## Control Flow
- `main()` initializes the key tables and seeds the parser with `init_key_data`.
- It opens the map input file named on the command line and tokenizes each line.
- Each mapping line is parsed into modifiers, a physical key value, and a Speakup function token following `=`.
- `get_shift_value()` interns each unique modifier-state combination and grows `max_states`.
- After parsing, the program patches in additional release-state mappings for `spk_key` and `spk_lock` combinations.
- Finally, it prints a compact table: map version, number of used keys, number of shift states, shift-state list, flags, per-key data rows, and a trailing sentinel/version pair.

## Dependencies
- Host C library headers such as `<stdio.h>`, `<stdlib.h>`, and `<string.h>`.
- `utils.h` parser helpers like `open_input`, `find_key`, `add_key`, `oops`, `infile`, and `lc`.
- Generated `mapdata.h`, which is built earlier by `makemapdata`.
- Consumed by the Speakup Makefile as a `hostprog`, not linked into the kernel image.

## Integration Points
- Produces the data format that later becomes `speakupmap.h`, which `main.o` in the Speakup core consumes.
- The version field `map_ver` gives the runtime a way to detect or sanity-check generated map compatibility.
- The extra handling for `spk_key` and `spk_lock` binds the generator tightly to Speakup's modifier semantics rather than generic keyboard mapping.

## Risks
- Input parsing is strict and aborts on malformed tokens, duplicate bindings, unknown names, or too many shift states.
- The generator hardcodes support for at most 16 shift states plus the base entry; larger or more complex maps would fail.
- The output format is positional and compact rather than self-describing, so any producer/consumer drift would be easy to miss until runtime misbehavior.

## Test/Build Signals
- Built as `hostprogs += genmap` and invoked by the `GENMAP` rule in the Speakup Makefile.
- Requires `mapdata.h` to exist before `genmap.o` compiles, which is an explicit build dependency signal.
- The program exits nonzero with human-readable parser diagnostics when map generation fails, making build breakage visible immediately.
