# Research: sources/libunwind/src/riscv/Gstep.c

## Purpose
Implements RISC-V frame stepping. It combines DWARF stepping with explicit Linux signal-frame reconstruction and a simple fallback that uses the saved return address when metadata is missing.

## Important APIs/Data Structures
Main API is `unw_step(unw_cursor_t *cursor)`. Important helper is `riscv_handle_signal_frame()`, which rebuilds the cursor from the Linux `rt_sigframe` layout and populates DWARF locations for saved registers.

## Control Flow
The function temporarily enables address validation, checks whether the current IP is a signal-return trampoline, and if so rebuilds the cursor from the saved signal context and returns success. Otherwise it restores the caller’s validation policy and tries `dwarf_step()`. If DWARF fails, it falls back to the saved `ra`/`x1` location as the next PC and clears the saved RA location entry so it is not reused as an ordinary preserved register.

## Dependencies
Depends on `unwind_i.h`, `offsets.h`, Linux signal-frame layout, the detector in `Gis_signal_frame.c`, and optional address validation from `Ginit.c`.

## Integration Points
Core stack-walking implementation for RISC-V. Resume, save-location, and proc-info queries all depend on the CFA/IP/register locations it computes.

## Risks
Main risks are Linux ABI assumptions for signal frames and the limited nature of the RA fallback, which cannot reconstruct a full register set when DWARF is absent.

## Test/Build Signals
Runtime signal should include normal DWARF frames, metadata-poor frames that need the RA fallback, and real signal-handler frames.
