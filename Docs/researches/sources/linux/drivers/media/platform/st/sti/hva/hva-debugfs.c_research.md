# Research: sources/linux/drivers/media/platform/st/sti/hva/hva-debugfs.c

## Purpose
This file implements optional debugfs reporting and performance accounting for the HVA encoder.

## Important APIs/data structures
Important functions include `hva_dbg_perf_begin`, `hva_dbg_perf_end`, internal performance computation helpers, context formatting, and debugfs file operations/creation/removal routines. It formats `hva_ctx` stream/frame/control/debug counters and can dump hardware registers through `hva_hw_dump_regs`.

## Control flow
Encoding code calls `hva_dbg_perf_begin` before hardware work and `hva_dbg_perf_end` after a stream buffer is produced. The helpers compute duration, period, fps, and bitrate windows. Debugfs read paths iterate active contexts, compute current averages, and print frame info, stream info, controls, errors, performance counters, and hardware state.

## Dependencies
The file depends on Linux debugfs/seq_file, `hva.h` for context/device structures, and `hva-hw.h` for register dump support.

## Integration points
It is linked only under `CONFIG_VIDEO_STI_HVA_DEBUGFS`. The core encoder can use the performance hooks regardless of whether users read debugfs, and debugfs exposes internal state for diagnostics.

## Risks
Performance counters rely on begin/end call ordering and timestamps from produced stream buffers. Debugfs readers must tolerate contexts changing while encoding. Reported values are diagnostics, not synchronization primitives.

## Test/build signals
Build signals require `DEBUG_FS` and the Makefile conditional object. Runtime signals include debugfs entries appearing, context reports rendering without crashes, and performance values updating after encoded frames.
