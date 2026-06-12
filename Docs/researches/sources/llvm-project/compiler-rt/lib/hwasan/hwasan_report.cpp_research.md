# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_report.cpp

## Purpose
This file implements HWASan diagnostics for tag mismatches, invalid frees, allocation-tail overwrites, register dumps, report buffering, and report callbacks. It tries to classify failures as stack, heap, use-after-free, heap overflow, or global overflow when possible.

## Important APIs/Data Structures
Important classes include `ScopedReport`, `SavedStackAllocations`, `Decorator`, `BaseReport`, `InvalidFreeReport`, `TailOverwrittenReport`, and `TagMismatchReport`. Important helpers include `FindHeapAllocation`, `PrintStackAllocations`, `TagsEqual`, `GetGlobalSizeFromDescriptor`, `PrintTagsAroundAddr`, and exported functions `ReportInvalidFree`, `ReportTailOverwritten`, `ReportTagMismatch`, `ReportRegisters`, and `__hwasan_set_error_report_callback`.

## Control Flow
Report construction snapshots the failing address, pointer tag, mismatch offset, heap chunk, stack/heap allocation histories, overflow candidates, and surrounding shadow bytes. Destructors print the final report, stack traces, address descriptions, tag dumps, optional register dumps, help URLs, and summaries. `ScopedReport` serializes report-buffer access, invokes callbacks, sets abort messages, and terminates for fatal reports.

## Dependencies
The file depends on HWASan allocator, globals, mapping, thread/thread-list, sanitizer internal allocator, arrays, flags, mutex, report decorators, stack depot, stack-trace printer, symbolizer, and `dladdr` for global/module lookup.

## Integration Points
`hwasan.cpp`, allocator invalid-free/tail checks, signal handlers, and external report callback registration all enter this file. It consumes per-thread stack and heap ring buffers populated by thread and allocator code.

## Risks
Reporting must avoid racing with live ring buffers, so it copies state before printing. Symbolization and global descriptor lookup can fail, producing less precise diagnostics. Fatal report destruction calls `Die`, so object lifetime and output ordering are significant.

## Test/Build Signals
Runtime tests for tag mismatch, UAF, stack-use-after-scope, heap/global overflow reports, invalid free, tail overwrite, register printing, and report callbacks validate this file.
