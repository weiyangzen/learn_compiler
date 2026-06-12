# Research: sources/gcc/libgo/runtime/print.c

## Purpose
This file implements libgo’s minimal runtime formatting and buffered-print support used for diagnostics, panics, and low-level debugging. It is intentionally tiny compared with full `fmt` support and writes through runtime primitives rather than stdio.

## Important APIs/data structures
- `runtime_printf(const char *fmt, ...)`: debug-oriented formatter.
- `runtime_snprintf(byte *buf, int32 n, const char *fmt, ...)`: writes into `g->writebuf`.
- `go_vprintf(const char *, va_list)`: central format parser.
- Helper writers `runtime_prints`, `runtime_printbyte`.
- Uses runtime printer entrypoints such as `gwrite`, `runtime_printint`, `runtime_printhex`, `runtime_printstring`, `runtime_printeface`, `runtime_printiface`.
- Uses `Slice` and current `G` state from `runtime.h`.

## Control flow
`runtime_printf` and `runtime_snprintf` both delegate to `go_vprintf`. `runtime_snprintf` first points `g->writebuf` at the provided destination and constrains capacity to `n - 1`, ensuring final NUL termination after formatting. `go_vprintf` acquires a print lock, scans the format string, emits literal spans through `gwrite`, and handles a narrow switch of format verbs (`%d`, `%D`, `%x`, `%X`, `%S`, `%e`, `%i`, `%a`, etc.) by calling dedicated runtime print helpers. It finally emits any remaining literal bytes and unlocks.

## Dependencies
- `runtime.h` and `array.h`.
- C varargs support.
- Complex-number and math headers for matching argument types, though formatting logic itself defers to runtime helpers.
- Special Clang/x86 split-stack attributes to avoid unsupported varargs + split-stack code generation.

## Integration points
- Used across runtime fatal reporting, panic paths, scheduler diagnostics, and signal-register dumps.
- `runtime_snprintf` relies on `g->writebuf`, so it integrates with per-goroutine buffered output rather than libc buffers.

## Risks
- Format support is intentionally incomplete; adding verbs without coordinating with runtime expectations could break diagnostic callers.
- `runtime_snprintf` assumes `n > 0`; with `n == 0` the `n-1` capacity expression underflows.
- Printing while the runtime is already in a compromised state can still be risky despite locking.

## Test/build signals
- Clang-specific `no_split_stack` annotations are explicit build accommodations.
- Behavior is validated indirectly by virtually every runtime panic or debug print; no dedicated unit tests are embedded here.
