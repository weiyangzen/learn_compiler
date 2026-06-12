# Research: sources/linux/tools/testing/selftests/arm64/bti/assembler.h

## Purpose
This assembly header provides macros for BTI test functions and GNU property note emission.

## Important APIs/Data Structures
It defines GNU property constants, `startfn`/`endfn`, `emit_aarch64_feature_1_and`, PAC hint macros, BTI hint macros for `c`, `j`, and `jc`, and the dispatching `bti` macro.

## Control Flow
Assembly sources use `startfn` to declare functions and `emit_aarch64_feature_1_and` to emit ELF notes indicating whether the binary advertises BTI/PAC based on the `BTI` preprocessor value.

## Dependencies
It depends on the assembler preprocessor receiving `BTI=0` or `BTI=1` from the Makefile.

## Integration Points
Included by BTI assembly sources such as `start.S`, `syscall.S`, `teststubs.S`, and `trampoline.S`.

## Risks
Incorrect property note emission would make the kernel treat the binary with the wrong BTI policy. Hint encodings must match arm64 architectural BTI/PAC definitions.

## Test/Build Signals
Assembler output must contain correctly typed functions and `.note.gnu.property` metadata. Runtime BTI behavior in `test.c` indirectly validates these macros.
