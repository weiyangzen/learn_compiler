# Research: sources/llvm-project/lld/Common/DriverDispatcher.cpp

## Purpose
This file implements lld's common driver dispatcher. It selects the correct linker flavor from `argv[0]`, `-flavor`, and GNU `-m` target options; expands response files when necessary to detect MinGW/PE targets; runs the selected driver; and wraps library-mode execution in crash recovery so callers can safely invoke lld repeatedly.

## Important APIs/Data Structures
`getFlavor` maps flavor strings to `Flavor` enum values. `parseProgname`, `parseFlavorWithoutMinGW`, `isPETarget`, and `parseFlavor` implement flavor inference. `whichDriver` selects a `Driver` function from an array of `DriverDef`. Public state `inTestOutputDisabled` suppresses output in tests. `unsafeLldMain` runs the selected driver and optionally exits early. `lldMain` wraps execution and cleanup in `CrashRecoveryContext` and returns `Result{retCode, canRunAgain}`.

## Control Flow
The dispatcher copies argv into a mutable vector, strips `-flavor` when present, otherwise derives flavor from executable name. GNU flavor may be rewritten to MinGW if `-m` names a PE target, including inside expanded response files. If no matching driver exists, a stub driver returns failure. In non-early-exit mode, the global context is destroyed after driver execution, then destroyed again under crash recovery for cleanup assurance.

## Dependencies
The file depends on common context, driver declarations, error handling, memory, LLVM STL helpers, command-line response expansion, crash recovery, paths, process utilities, host triples, and target triples.

## Integration Points
The top-level lld executable and library entry points call `lldMain`/`unsafeLldMain` with available driver definitions. Each concrete driver is isolated behind the common `Driver` function type. `CommonLinkerContext` lifecycle is controlled here.

## Risks
Flavor inference is user-visible compatibility behavior; mistakes can route GNU PE links to the wrong driver. Response-file expansion errors make target detection indeterminate. Crash recovery may mark the process non-reusable if cleanup crashes. `exitEarly` intentionally bypasses normal C++ cleanup.

## Test/Build Signals
Tests should cover `-flavor`, executable-name aliases, GNU `-m` PE detection, response-file target detection, missing/invalid flavor errors, repeated library invocations, and crash recovery `canRunAgain` behavior.
