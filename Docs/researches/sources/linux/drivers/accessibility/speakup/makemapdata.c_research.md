# Research: sources/linux/drivers/accessibility/speakup/makemapdata.c

## Purpose
- Implements a host-side helper program that scans Linux input headers plus `spk_priv_keyinfo.h` and emits a C initializer table mapping symbolic key names to numeric values and Speakup-specific shift semantics.
- Its job is build-time data generation rather than kernel runtime behavior.

## Important APIs/Data Structures
- The main local routines are `get_define()` and `main()`, while most stateful operations come from `utils.h` helpers such as `open_input()`, `add_key()`, `find_key()`, and the global hash table of `struct st_key` entries.
- Important data elements are `buffer`, the `def_name`/`def_val` parser outputs provided by `utils.h`, and the final `init_key_data[]` table printed to stdout.

## Control Flow
- The tool initializes a key table with built-in shift modifiers, opens `include/linux/input.h`, `include/uapi/linux/input-event-codes.h`, and `spk_priv_keyinfo.h`, parses `#define` lines with a simple token scanner, and records matching `KEY_*` or Speakup command symbols.
- After collecting symbols it walks the hash table and prints one generated `struct st_key_init` entry per discovered mapping, ending with a `"."` sentinel row.

## Dependencies
- Depends on the parser and hash-table support from `utils.h`, plus environment variables `TOPDIR` and `SPKDIR` to locate source headers when it is not run from the default kernel-tree layout.
- It also depends on `spk_priv_keyinfo.h` preserving recognizable define shapes; compound expressions are only partially supported through the file's narrow `base + offset` parser.

## Integration Points
- This file is part of the tooling that keeps Speakup's symbolic key definitions synchronized with Linux input keycodes and the private Speakup command namespace.
- Its output feeds generated key-definition artifacts used by the broader keymap machinery in `main.c` and the Speakup map sources.

## Risks
- Parsing is intentionally simplistic: it relies on `atoi()`, `sscanf()`, and direct string chopping, so more complex macro expressions or formatting changes in the input headers can silently drop mappings or miscompute values.
- Because it is a generator, bad output may not fail until much later when the produced key table is compiled into the kernel or loaded by the runtime keymap parser.

## Test/Build Signals
- A useful build signal is that the program emits a complete `init_key_data[]` table without parse failures or missing Speakup command constants.
- The downstream validation signal is that the generated keymap data can be consumed by Speakup's keymap-loading code without version or bounds errors.
