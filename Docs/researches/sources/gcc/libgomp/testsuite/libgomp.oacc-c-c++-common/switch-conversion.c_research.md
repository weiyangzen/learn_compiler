# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/switch-conversion.c

## Purpose
Companion regression for PR tree-optimization/85063 that checks switch conversion still works when the switch lives in a device routine called from an OpenACC parallel region.

## Important APIs/Data Structures
Defines `foo(int)` as `#pragma acc routine seq` and `__attribute__((noinline))` to force a separate device-callable routine containing the switch. `main` uses a one-element `n` array copied through a parallel region.

## Control Flow
`main` sets `n[0]` to `4`, enters a parallel region, calls `foo(n[0])`, stores the result, then aborts unless the value remains `4`. `foo` performs a simple four-way switch on the low two bits.

## Dependencies
Depends on the OpenACC routine lowering path, sequential device routine support, and the `-ftree-switch-conversion` pass. Uses `abort` from `<stdlib.h>`.

## Integration Points
Tests the interaction between middle-end switch conversion and offloaded routine outlining, not just kernel-body code generation. It is a useful complement to the inlined switch variant because routine metadata and call lowering are separate code paths.

## Risks
The enforced `noinline` shape is intentional; if future compilers ignore or alter that behavior, the test may stop covering the intended path. It also validates only one small switch dispatch pattern.

## Test/Build Signals
The build is explicitly configured with `-ftree-switch-conversion`. Pass/fail is determined solely by whether the post-kernel value matches the expected return from `foo`.
