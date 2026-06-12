# Research: sources/gcc/libgo/go/runtime/testdata/testprogcgo/traceback_c.c

## Purpose
This file supplies C frames and cgo traceback/symbolizer callbacks for runtime traceback tests. It lets the Go runtime observe known C call stacks, inject crashes in either C or Go, and verify custom traceback and symbolization hooks.

## Important APIs/Data Structures
- Global state:
  - `char *p;`
  - `int crashInGo;`
- External Go function: `h1(void)`
- C call chain:
  - `tracebackF1() -> tracebackF2() -> tracebackF3()`
- Callback argument structs:
  - `struct cgoTracebackArg { uintptr_t context, sigContext, *buf, max; }`
  - `struct cgoSymbolizerArg { uintptr_t pc, lineno, entry, more, data; const char *file, *func; }`
- Hook functions:
  - `cgoTraceback(void* parg)`
  - `cgoSymbolizer(void* parg)`

## Control Flow
The file has two main paths:
1. Crash path: `tracebackF1` calls down to `tracebackF3`. If `crashInGo` is set, `tracebackF3` calls back into Go via `h1`; otherwise it dereferences `p` and writes through it, intentionally crashing in C.
2. Hook path: `cgoTraceback` fills the supplied PC buffer with sentinel values `1, 2, 3, 0`. `cgoSymbolizer` checks that `pc == data + 1`, sets a file string accordingly, writes `lineno = data + 1`, then increments `data` to support multi-entry symbolization.

## Dependencies
- `<stdint.h>`
- Go-exported function `h1`
- Surrounding runtime test support that registers `cgoTraceback` and `cgoSymbolizer`
- Build tags exclude `gccgo`

## Integration Points
- The C call chain creates recognizable non-Go frames for traceback tests.
- `cgoTraceback` and `cgoSymbolizer` implement the callback ABI the Go runtime uses for cgo stack unwinding and symbolization.
- The `crashInGo` flag lets the same C scaffold test both C-origin and Go-origin crash paths.

## Risks
- Intentional crash behavior means misuse outside the test harness is process-fatal.
- The callbacks assume the caller provides correctly initialized buffer/data fields.
- Symbolizer correctness depends on the consumer interpreting the `more`/`data` protocol exactly.

## Test/Build Signals
- Comments explicitly identify this as companion C definitions for `traceback.go`.
- The handcrafted PC buffer and symbolizer outputs show the file is designed to make expected traceback output deterministic.
