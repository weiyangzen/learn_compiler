# Research: sources/linux/tools/include/asm/alternative.h

## Purpose
Stubs or minimally supports the kernel `ALTERNATIVE` assembly macro for tools builds.

## Important APIs/data structures
Defines an s390 assembly `.macro ALTERNATIVE` that emits the old instruction, and otherwise defines `ALTERNATIVE` as `#`.

## Control flow
Preprocessor selection is based on `__s390x__` and `__ASSEMBLY__`; non-s390 builds effectively disable alternative patching syntax.

## Dependencies
Relies on assembler preprocessing context for the macro form.

## Integration points
Allows assembly sources such as x86 memcpy code used by perf benchmarks to compile in the tools environment.

## Risks
Runtime alternative instruction patching is not modeled. Assembly relying on real alternatives may compile but not receive optimized replacement code.

## Test/build signals
Build assembly users on s390 and non-s390 toolchains; failures typically appear as assembler syntax errors.
