# Research: sources/linux/block/partitions/Makefile

## Purpose
This Makefile maps partition-parser Kconfig symbols to object files. It is the build-system layer that decides which parser implementations are linked into the block partition subsystem.

## Important APIs/Data Structures
- `obj-$(CONFIG_BLOCK) += core.o` makes `core.c` the unconditional hub for partition scanning whenever block support is enabled.
- Optional parsers such as `acorn.o`, `amiga.o`, `atari.o`, `aix.o`, `cmdline.o`, and `efi.o` are included only when their matching `CONFIG_*` symbols are enabled.
- The file reflects a one-object-per-format pattern, with probe orchestration left to `core.c`.

## Control Flow
- There is no runtime flow; the Makefile participates in Kbuild evaluation.
- Kbuild expands the `obj-$(CONFIG_...)` assignments so only selected parsers are compiled and linked.

## Dependencies
- Depends on Kbuild and on the Kconfig symbols defined in `partitions/Kconfig`.
- Must stay aligned with actual source filenames and with the `#ifdef` declarations in `check.h` and `core.c`.

## Integration Points
- This file is the bridge between configuration symbols and the runtime `check_part[]` probe list.
- Missing or stale entries here would make a parser symbol ineffective even if `core.c` knows about the function.

## Risks
- Build drift is the main risk: renaming a source file or config symbol without updating this file silently removes parser coverage.
- `core.o` is foundational; if it stops being unconditional under `CONFIG_BLOCK`, partition detection disappears entirely.

## Test/Build Signals
- The strongest signal is the generated build graph: selected parser objects should appear in the block partition objects.
- Kernel builds with combinations of parser options verify that symbol-to-object wiring remains valid.
