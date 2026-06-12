# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_symbolizer_posix_libcdep.cpp

## Purpose
This file is the main POSIX-side symbolizer bootstrap and dispatch layer. It provides demangling helpers, subprocess management for external symbolizers, an `addr2line` pooling implementation, optional weak-hook integration with an internal symbolizer, and the tool-selection policy used to initialize the platform `Symbolizer`.

## Important APIs/Data Structures
- `DemangleCXXABI`, `DemangleSwift`, and `DemangleSwiftAndCXX`: shared name demangling entry points.
- `SymbolizerProcess::StartSymbolizerSubprocess`: generic launcher for external symbolizer child processes.
- `Addr2LineProcess` and `Addr2LinePool`: external `addr2line` adapter with one subprocess per module path.
- `InternalSymbolizer`: wrapper around weak `__sanitizer_symbolize_*` hooks when an in-process symbolizer is linked.
- `ChooseExternalSymbolizer` and `ChooseSymbolizerTools`: ordered policy functions that populate the tool chain.
- `Symbolizer::PlatformInit` and `LateInitialize`: POSIX platform initialization entry points.

## Control Flow
- `InitializeSwiftDemangler` resolves `swift_demangle` early via `dlsym` to avoid allocator and TLS side effects during reporting.
- `CreateTwoHighNumberedPipes` deliberately avoids file descriptors `0`, `1`, and `2` so child/parent pipe handling stays safe even when the client application closed standard streams.
- `StartSymbolizerSubprocess` validates the configured tool path, builds argv via virtual `GetArgV`, launches either `posix_spawn` or a fork/exec-style subprocess, then waits briefly to confirm the child is still alive.
- `Addr2LinePool::SymbolizePC` selects or creates a module-specific `Addr2LineProcess`, sends the queried module offset plus a dummy address terminator probe, then parses the multiline response.
- `InternalSymbolizer::get` is enabled only when weak hook symbols are present, and immediately propagates runtime flags for demangling and inline-frame behavior into the hooked symbolizer.
- `ChooseSymbolizerTools` applies a strict order: optional markup tool, internal symbolizer, libbacktrace, configured or discovered external tool, and finally on Apple a `DlAddrSymbolizer` fallback with explicit warnings when nothing better exists.

## Dependencies
- POSIX environment plus `dlsym`, `pipe`, `wait`, `unistd`, and platform-specific process helpers.
- Sanitizer flags from `common_flags()`, allocator support, path lookup helpers, and parsing functions from the symbolizer internals.
- Optional integrations: Swift runtime demangler, C++ ABI demangler, weak internal symbolizer hooks, libbacktrace, LLVM symbolizer, `atos`, and `addr2line`.

## Integration Points
- This is the central link between platform symbolizer policy and concrete tool implementations defined in other files such as `sanitizer_symbolizer_mac.cpp` and `sanitizer_symbolizer_markup.cpp`.
- It feeds the initialized `Symbolizer` used by stack trace printing, error summaries, and report rendering.
- Runtime flags like `symbolize`, `enable_symbolizer_markup`, `external_symbolizer_path`, `allow_addr2line`, `demangle`, and `symbolize_inline_frames` all influence the resulting tool chain here.

## Risks
- Symbolizer startup is sensitive to filesystem visibility, PATH contents, and sandbox policy; invalid or inaccessible binaries produce degraded output rather than full failure.
- The weak-hook path assumes the hooked implementation obeys the expected protocol for code, data, frame, flush, and demangle operations.
- `addr2line` parsing depends on a hard-coded output terminator string; unexpected tool output changes can break response framing.
- External subprocesses introduce latency and failure modes that the report path must tolerate.

## Test/Build Signals
- Built only under `SANITIZER_POSIX`.
- The code emits detailed `VReport` and `Report` diagnostics when selecting tools or failing to launch them, which provides strong runtime observability.
- The explicit fallback ordering, along with `LateInitialize` eager Swift demangler setup, suggests the file is exercised through integration tests rather than unit tests.
