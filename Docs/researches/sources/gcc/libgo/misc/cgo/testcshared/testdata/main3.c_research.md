# Research: sources/gcc/libgo/misc/cgo/testcshared/testdata/main3.c

## Purpose
This harness checks that `main.main` is exported from a c-shared build where downstream consumers expect to find it.

## Important APIs/Data Structures
The key APIs are `dlopen`, `dlsym`, and the symbol name `main.main`.

## Control Flow
The program opens the shared library, looks up `main.main`, errors if the symbol is missing, and otherwise prints `PASS` without invoking it.

## Dependencies
It depends on dynamic loading and on the c-shared build exporting the Go `main.main` symbol on the tested targets.

## Integration Points
The comment notes a real consumer: `golang.org/x/mobile/app` on android/arm.

## Risks
Symbol-presence checks do not verify callability, so this catches export-surface regressions but not deeper runtime execution problems.

## Test/Build Signals
The main signal is successful `-buildmode=c-shared` loading or symbol lookup plus the expected `PASS`/stderr checks in the C driver.
