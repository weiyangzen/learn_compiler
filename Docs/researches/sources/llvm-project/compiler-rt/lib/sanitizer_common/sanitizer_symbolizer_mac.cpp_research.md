# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_symbolizer_mac.cpp

## Purpose
Implements Apple-specific symbolization helpers for sanitizer runtimes. It provides a fast `dladdr`-based symbolizer and an `atos` subprocess-backed symbolizer for richer file, line, module, and inline-frame information on Darwin platforms.

## Important APIs and Data Structures
`DlAddrSymbolizer::SymbolizePC` and `SymbolizeData` fill `SymbolizedStack` and `DataInfo` from `dladdr`. `AtosSymbolizerProcess` extends `SymbolizerProcess` to launch `atos -p <pid>` and detect output termination, with optional `-i` inline frames. `ParseCommandOutput` converts one `atos` line into function, module, source file, line, and start address fields. `AtosSymbolizer` owns an `AtosSymbolizerProcess *process_` allocated from `LowLevelAllocator`.

## Control Flow
`DlAddrSymbolizer` calls `dladdr`, rejects missing symbol names, demangles through `DemangleSwiftAndCXX`, and computes function offsets only when the reported symbol address is sane. `AtosSymbolizerProcess::StartSymbolizerSubprocess` records the current PID before delegating process startup to the shared `SymbolizerProcess`. `AtosSymbolizer::SymbolizePC` sends a hex address to `atos`, loops over returned lines when inline frames are enabled, parses each line, builds a linked `SymbolizedStack`, and falls back to `dladdr` for a missing top-frame start address. Data symbolization sends the same command and disables the process pointer on parse failure.

## Dependencies
The file is compiled only under `SANITIZER_APPLE`. It depends on Darwin headers (`dlfcn.h`, `unistd.h`, `util.h`, `sys/wait.h`), sanitizer allocation and Mac helpers, `sanitizer_symbolizer_mac.h`, `SymbolizerProcess`, common flags, and internal string/allocation utilities.

## Integration Points
`AtosSymbolizer` and `DlAddrSymbolizer` are selected by the POSIX symbolizer initialization path in `sanitizer_symbolizer_posix_libcdep.cpp`. The produced `SymbolizedStack` and `DataInfo` feed the common stack trace printer and report summary code. The subprocess protocol relies on the generic `SymbolizerProcess::SendCommand` implementation.

## Risks
The `atos` parser is format-sensitive and may fail if Apple changes line formats. `ParseCommandOutput` contains many owned string allocations and partial-output cases, so ownership assumptions are important. `dladdr` can report symbol addresses that do not precede the queried PC; the code guards offset calculation, but bad module data can still reduce report quality. If the `atos` subprocess becomes unavailable, symbolization degrades rather than recovering with a restarted process in the data path.

## Test and Build Signals
Build coverage comes from Apple sanitizer runtime builds with `SANITIZER_APPLE`. Behavioral signals should include ASan/TSan crash reports on macOS with and without `symbolize_inline_frames`, reports when `/usr/bin/atos` is unavailable, Swift/C++ demangling output, and data symbolization of global variables. Parser regressions are most visible as missing function/file lines or `WARNING: atos failed to symbolize address`.
