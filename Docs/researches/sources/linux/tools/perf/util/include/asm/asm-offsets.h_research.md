# Research: sources/linux/tools/perf/util/include/asm/asm-offsets.h

## Purpose
This file is a perf-local stub for `<asm/asm-offsets.h>`. It exists so user-space perf code or imported kernel assembly-support code can include the kernel-style header without requiring generated kernel offset definitions.

## Important APIs/Data Structures
There are no APIs, macros, or data structures beyond the SPDX marker and `/* stub */` comment.

## Control Flow
There is no runtime or preprocessing control flow in this file. Inclusion simply succeeds and contributes no declarations.

## Dependencies
The file has no includes and no direct dependencies.

## Integration Points
Its integration point is the include path compatibility layer under `tools/perf/util/include/asm`. Code copied from, or shared with, kernel sources can include `asm/asm-offsets.h` while building in perf's user-space environment.

## Risks
The main risk is accidental reliance on real offset macros. Any code that actually needs generated kernel offsets will compile incorrectly or fail later because this stub intentionally provides none.

## Test/Build Signals
The useful signal is successful perf tool compilation where kernel-derived code includes this header. There is no standalone behavior to unit test.
