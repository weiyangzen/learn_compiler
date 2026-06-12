# Research: sources/libunwind/src/aarch64/Gstep.c

## Purpose
This file is the core AArch64 frame-stepper. It recognizes signal frames, understands a few architecture-specific edge cases such as PLT stubs and SVE signal context, and otherwise delegates the actual unwind advance to the shared DWARF engine.

## Important APIs/Data Structures
- `unw_step(unw_cursor_t *)` is the exported stepping API.
- `is_plt_entry()` inspects instruction words to recognize procedure-linkage trampolines.
- `get_sve_vl_signal_loc()` and `aarch64_handle_signal_frame()` recover signal-frame register locations, including the SVE vector-length slot.
- `dwarf_step()` remains the common stepping backend once target-specific checks pass.

## Control Flow
The stepper temporarily enables strict address validation, checks whether the current frame is a signal frame, and if so reconstructs the register locations from the saved signal context. If signal-frame classification fails because the IP is unreadable, it attempts recovery via LR. Otherwise it restores normal validation policy and delegates to `dwarf_step()`, with additional architecture-specific postprocessing around PC and frame interpretation.

## Dependencies
- Depends on `dwarf_i.h`, `unwind_i.h`, and generated signal-context offsets.
- Depends on the local accessor table to read instruction words and signal-context memory.
- Direct includes in the file: `"dwarf_i.h"`, `"unwind_i.h"`, `"offsets.h"`.
- Locally defined functions or helpers include: `files`, `get_sve_vl_signal_loc`, `aarch64_handle_signal_frame`, `unw_step`.

## Integration Points
- This is the central step operation that every higher-level cursor traversal API relies on.
- Its signal-frame format fields must stay in sync with `Gresume.c` and `Gis_signal_frame.c`.
- The file belongs to the AArch64 source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-aarch64.la` variant.

## Risks
- Signal-frame reconstruction is deeply ABI-specific; a wrong offset can corrupt all following frames.
- The SVE reserved-area scan assumes kernel layout details and fixed bounds, so new record types or layout changes can break detection.
- Heuristic recovery from invalid IP by loading LR is useful but can also hide underlying corruption.
- The listed source is 262 lines long, so review effort should be scaled to a relatively large implementation surface.

## Test/Build Signals
The file belongs to the AArch64 source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-aarch64.la` variant. This file is a primary integration point and is usually exercised by broad unwind regression suites rather than file-local tests.
