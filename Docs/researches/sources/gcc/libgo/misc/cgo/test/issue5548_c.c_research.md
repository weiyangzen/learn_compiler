# Research: sources/gcc/libgo/misc/cgo/test/issue5548_c.c

## Purpose
This fixture checks that calling an exported Go function from C with a `GoString` argument remains correct even after the C helper clobbers a large amount of stack memory first.

## Important APIs/Data Structures
The main pieces are `clobber_stack`, `call_go`, `issue5548FromC`, and the `GoString` struct from `_cgo_export.h`.

## Control Flow
The top-level `issue5548_in_c` first fills a volatile stack buffer, then builds a `GoString` and integer argument and forwards them to the Go export through `call_go`.

## Dependencies
It depends on cgo’s generated `GoString` ABI and on the Go export `issue5548FromC`.

## Integration Points
It integrates with the regression test for argument passing and stack handling around `GoString` values.

## Risks
Because the test intentionally perturbs stack state, it is sensitive to ABI mismatches and compiler optimization changes. Any disagreement over `GoString` layout would immediately surface here.

## Test/Build Signals
The natural validation path is the cgo test that compiles this fixture and checks the cross-language behavior it encodes.
