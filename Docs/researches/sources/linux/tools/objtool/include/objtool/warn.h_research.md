# Research: sources/linux/tools/objtool/include/objtool/warn.h

## Purpose
Centralizes objtool warning, error, debug, backtrace, and location-formatting macros.

## Important APIs/Data Structures
- `offstr()` maps a section/offset to a function or symbol-relative string, optionally including section addresses.
- `WARN`, `WARN_FUNC`, `WARN_INSN`, `ERROR`, `ERROR_ELF`, `ERROR_GLIBC`, and related macros produce consistent diagnostics.
- `BT_INSN()` prints verbose/backtrace instruction context using disassembly.
- Global `debug` and `indent` drive debug output through `dbg()` and `dbg_indent()`.
- `dbg_checksum()` emits livepatch checksum tracing for selected functions.

## Control Flow
Diagnostic macros format `objname`, severity, and optional source/function context. `WARN_INSN()` suppresses duplicate symbol warnings by setting `sym->warned`. Debug indentation uses a cleanup attribute to decrement indentation on scope exit.

## Dependencies
Depends on libc/system headers, `objtool/builtin.h`, and `objtool/elf.h`. Backtrace output depends on `objtool_disas_insn()`.

## Integration Points
Used across objtool command, ELF, checker, ORC, special-section, signal, and KLP code. `opts.werror`, `opts.verbose`, `opts.backtrace`, and `opts.sec_address` affect output.

## Risks
Macros allocate strings and rely on callers passing valid sections/offsets. Cleanup-based indentation is compiler-specific. Warning suppression in `WARN_INSN()` is symbol-scoped, so later distinct issues in the same symbol may be hidden intentionally.

## Test/Build Signals
Visible signals are stable diagnostic prefixes, `--werror` severity promotion, verbose instruction backtraces, and debug indentation in KLP or checksum debug runs.
