# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_symbolizer_mac.cpp

## Purpose
This file implements Darwin-specific online symbolization helpers. It provides a lightweight `dladdr`-based symbolizer and a subprocess-backed `atos` symbolizer so sanitizer reports on Apple platforms can resolve function names, file names, and offsets without using the generic POSIX tool chain.

## Important APIs/Data Structures
- `DlAddrSymbolizer`: `SymbolizerTool` implementation that resolves code and data symbols with `dladdr`.
- `AtosSymbolizerProcess`: `SymbolizerProcess` subclass that launches `atos` with `posix_spawn` semantics and feeds it addresses through a pipe.
- `AtosSymbolizer`: `SymbolizerTool` wrapper that owns an `AtosSymbolizerProcess`.
- `ParseCommandOutput(...)`: parses the line-oriented `atos` response into symbol, module, file, line, and function-start information.
- `SymbolizedStack` and `DataInfo`: receive resolved function names, module names, source file names, line numbers, and start addresses.

## Control Flow
- `DlAddrSymbolizer::SymbolizePC` calls `dladdr`, demangles the symbol if present, and computes `function_offset` only when the reported symbol base does not exceed the queried address.
- `AtosSymbolizerProcess::StartSymbolizerSubprocess` formats the current PID into `pid_str_` before delegating to the generic subprocess launcher, because `atos -p <pid>` targets the current process image.
- `AtosSymbolizerProcess::GetArgV` builds the `atos` command line and injects `-d` only on macOS 10.9 to suppress a platform-specific deprecation warning.
- `AtosSymbolizer::SymbolizePC` sends `0x<addr>\n` to `atos`, parses the response, and falls back to `dladdr` if `atos` did not report a usable function start address.
- `AtosSymbolizer::SymbolizeData` uses the same subprocess path for data symbol lookup and disables the process pointer if parsing fails.

## Dependencies
- Darwin platform gating through `SANITIZER_APPLE`.
- System facilities: `dladdr`, `posix_spawn` support from the shared symbolizer process layer, `util.h`, `unistd.h`, `sys/wait.h`.
- Sanitizer internals: `DemangleSwiftAndCXX`, `internal_strdup`, `InternalFree`, `ExtractTokenUpToDelimiter`, `AddressInfo::kUnknown`, `GetMacosAlignedVersion`.

## Integration Points
- Included from the broader symbolizer selection logic in `sanitizer_symbolizer_posix_libcdep.cpp`, which chooses `AtosSymbolizer` or `DlAddrSymbolizer` on Apple platforms.
- Consumes the common `SymbolizerProcess` contract from `sanitizer_symbolizer_internal.h`.
- Supplies symbolized stack and data records to higher-level report printers in the sanitizer reporting stack.

## Risks
- `atos` output parsing is format-sensitive; unexpected output variations can silently degrade symbol quality or disable the subprocess path.
- `dladdr` can report a symbol address above the queried PC, so incorrect offset computation is explicitly guarded against.
- `AtosSymbolizer::SymbolizeData` nulls out `process_` on parse failure, which permanently disables later `atos` attempts for that tool instance.
- The implementation assumes subprocess access to `atos`; sandbox restrictions can leave only the lower-fidelity `dladdr` path.

## Test/Build Signals
- Only built when `SANITIZER_APPLE` is enabled.
- Behavior can be inferred from runtime diagnostics such as `WARNING: atos failed to symbolize address` and invalid-path warnings emitted by the shared subprocess layer.
- The explicit macOS 10.9 branch and the fallback to `dladdr` indicate compatibility coverage for older Apple runtime behavior.
