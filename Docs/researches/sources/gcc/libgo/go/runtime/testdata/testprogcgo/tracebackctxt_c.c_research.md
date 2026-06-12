# Research: sources/gcc/libgo/go/runtime/testdata/testprogcgo/tracebackctxt_c.c

## Purpose
This file supports runtime tests for cgo traceback contexts, including context acquisition, per-context traceback generation, symbolization, and preemption-related Go callbacks. It is more stateful than `traceback_c.c` because it verifies context consistency across callback phases.

## Important APIs/Data Structures
- Exported Go functions: `G1`, `G2`, `TracebackContextPreemptionGoFunction`
- Simple C-to-Go trampolines: `C1()`, `C2()`, `TracebackContextPreemptionCallGo(int i)`
- State:
  - static `int contextCount`
- Argument structs:
  - `struct cgoContextArg { uintptr_t context; }`
  - `struct cgoTracebackArg { uintptr_t context, sigContext, *buf, max; }`
  - `struct cgoSymbolizerArg { uintptr_t pc, lineno, entry, more, data; const char *file, *func; }`
- Hook functions:
  - `getContextCount`
  - `tcContext`
  - `tcContextSimple`
  - `tcTraceback`
  - `tcSymbolizer`

## Control Flow
- `C1` and `C2` immediately call into Go, providing stable C frames for mixed stacks.
- `tcContext` is stateful:
  - On first call with `context == 0`, it atomically increments `contextCount` and stores the new value as the context.
  - On later calls, it verifies the passed context matches the live count; otherwise it aborts, then decrements the count.
- `tcContextSimple` is a reduced variant that assigns context `1` when none is present.
- `tcTraceback` aborts if both `context` and `sigContext` are zero, otherwise emits `context` number of synthetic PCs derived from `context << 8`.
- `tcSymbolizer` emits two logical lines per PC by toggling `more` based on whether `file` is already set, and fills `file`, `func`, and `lineno`.
- `TracebackContextPreemptionCallGo` forwards to the exported Go function.

## Dependencies
- `<stdlib.h>`, `<stdint.h>`
- GCC legacy atomic builtins `__sync_add_and_fetch` and `__sync_sub_and_fetch`
- Go runtime test logic that registers these callbacks and interprets the callback ABI
- Build tags exclude `gccgo`

## Integration Points
- Implements the cgo context callback ABI used by runtime traceback tests.
- `contextCount` acts as an assertion mechanism ensuring callbacks for a test case are serialized as expected.
- `TracebackContextPreemptionCallGo` integrates this file with tests that mix traceback context handling and Go preemption.

## Risks
- `abort()` is used as the assertion mechanism, so any protocol violation terminates the process immediately.
- The synthetic context and PC encoding are test-specific contracts; callers must match them exactly.
- Shared global `contextCount` makes concurrent independent use unsafe by design.

## Test/Build Signals
- Comments explicitly state the atomic counter is there to catch erroneous multi-threaded callback use.
- Multi-line symbolizer output and variable-length traceback output signal that the file is probing edge cases of the runtime callback protocol, not only happy-path symbolization.
