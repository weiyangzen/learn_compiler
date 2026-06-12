# Research: sources/gcc/libgo/misc/cgo/testcarchive/testdata/main.c

## Purpose
This is the baseline `-buildmode=c-archive` harness. It verifies library initialization, ensures Go `main` does not run automatically, checks an exported function, and validates command-line handling hooks.

## Important APIs/Data Structures
It calls `install_handler`, `check_handler`, `DidInitRun`, `DidMainRun`, `FromPkg`, and `CheckArgs`, using headers `p.h` and `libgo.h`.

## Control Flow
The program installs a signal handler probe, checks that archive-mode init ran but Go main did not, validates `FromPkg() == 1024`, runs `CheckArgs`, prints `PASS`, and returns success or a descriptive error code.

## Dependencies
It depends on the generated c-archive headers and the companion Unix/Windows signal-handler helpers.

## Integration Points
This is the top-level executable that links against the generated c-archive and confirms the fundamental archive-mode contract.

## Risks
It assumes precise startup semantics: Go init must run before `main`, while Go main must not. Any archive-mode startup change will surface here immediately.

## Test/Build Signals
The main signal is successful `-buildmode=c-archive` linkage followed by the expected `PASS` or error-path behavior in the companion C harness.
