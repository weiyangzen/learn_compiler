# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/Procfs.cpp

## Purpose
`Procfs.cpp` implements Linux procfs helpers for reading cached CPU information, deriving logical CPU IDs, and reading the Yama ptrace policy value. These helpers support Linux process/plugin behavior that needs host CPU topology or ptrace policy diagnostics.

## Important APIs/data structures
`GetProcfsCpuInfo()` returns a cached `ArrayRef<uint8_t>` backed by a static `MemoryBuffer`. `GetAvailableLogicalCoreIDs(StringRef)` parses `processor:` lines into `std::vector<cpu_id_t>`. The no-argument `GetAvailableLogicalCoreIDs()` caches that parsed vector in a static `std::optional`. `GetPtraceScope()` reads `/proc/sys/kernel/yama/ptrace_scope` and parses it as an integer.

## Control flow
The CPU info read uses `getProcFile("cpuinfo")` once and returns a byte view over the buffer. Logical core parsing splits on newlines, splits each line at `:`, trims key/value fields, and converts values for keys named `processor`. The cached no-argument path obtains `/proc/cpuinfo`, reinterprets it as a string, parses it once, and returns an `ArrayRef` to the cached vector. `GetPtraceScope()` performs an uncached read, trims the file contents, and returns a conversion error for non-integer data.

## Dependencies
The implementation uses `lldb/Host/posix/Support.h` for `getProcFile`, LLVM `MemoryBuffer`, `StringRef`, `StringExtras`, `Expected`, and `Error`. It relies on Linux procfs file names and content formats.

## Integration points
The core ID list is used by Linux process and tracing code that needs valid CPU IDs for per-core operations. `GetPtraceScope()` can support attach diagnostics or permission guidance without hard-coding Yama file handling in higher layers.

## Risks
The cached CPU info path contains a likely bug: when `cpu_info_or_err` is in an error state, it calls `getError()` but does not return an `Error`. The subsequent dereference would be unsafe on failure. CPU parsing assumes `/proc/cpuinfo` uses `processor:` keys, which may vary on unusual architectures. Static caches do not update if CPU hotplug changes topology.

## Test/build signals
Useful tests would cover valid multi-processor cpuinfo, malformed processor IDs, empty cpuinfo, ptrace_scope parse failures, and missing proc files. Build signals are Linux-only availability of procfs support utilities and LLDB `cpu_id_t`.
