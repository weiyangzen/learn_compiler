# Research: sources/libunwind/src/x86_64/Gstash_frame.c

## Purpose
Classifies a just-unwound frame into a compact `unw_tdep_frame_t` description that the fast trace path can cache and replay.

## Important APIs/Data Structures
`tdep_stash_frame()`, `unw_tdep_frame_t`, `struct dwarf_reg_state`, `dwarf_stack_aligned()`.

## Control Flow
Starts from the raw DWARF register-state recipe and recognizes standard CFA-relative frames, GCC stack-alignment frames expressed through DWARF expressions, and signal-return frames. It writes compact offsets into `cursor->frame_info` so `Gtrace.c` can advance later samples without re-parsing full unwind info.

## Dependencies
Uses [unwind_i.h](/home/sansha-2/Github/learn_compiler/sources/libunwind/src/x86_64/unwind_i.h) and [ucontext_i.h](/home/sansha-2/Github/learn_compiler/sources/libunwind/src/x86_64/ucontext_i.h).

## Integration Points
Only matters when `dwarf_cursor.stash_frames` is enabled, which `Gtrace.c` does before calling `unw_step()`. `Lstash_frame.c` is the local-only mirror.

## Risks
The classification logic is heuristic and tuned to common ABI patterns. Any uncommon DWARF recipe falls back to `FRAME_OTHER`, causing fast trace to stop and callers to fall back to slow unwinding.

## Test/Build Signals
Performance-oriented tests `Gperf-trace`, `Lperf-trace`, `Gtest-trace`, `Ltest-trace`, and `Lrs-race` depend on this classification being stable.
