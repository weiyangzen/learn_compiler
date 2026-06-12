# Research: sources/llvm-project/lld/test/ELF/ctors_dtors_priority.s

## Purpose
Verifies legacy `.ctors*` and `.dtors*` sections are sorted by priority and that crtbegin/crtend filename variants receive special ordering.

## Important APIs/Data Structures
Defines `.ctors`, `.ctors.100`, `.ctors.005`, `.dtors`, `.dtors.100`, and `.dtors.005`, then links with companion crtbegin/crtend objects renamed as GCC and compiler-rt variants.

## Control Flow
The test builds the main object and three companion inputs, links executables with different crtbegin/crtend names, checks section byte order with `llvm-objdump -s`, and compares one renamed-output binary with `cmp`.

## Dependencies
Requires x86, `llvm-mc`, `ld.lld`, `llvm-objdump`, `cmp`, and `FileCheck`; companions are `Inputs/ctors_dtors_priority1.s`, `2.s`, and `3.s`.

## Integration Points
Covers lld's synthetic ordering for legacy constructor/destructor arrays and filename-based crt sentinel recognition.

## Risks
Wrong ordering can change program initialization/destruction order and break compatibility with GCC/compiler-rt startup objects.

## Test/Build Signals
`.ctors` and `.dtors` dumps match the checked sentinel/body/priority sequence, and `crtbeginS`/`crtendT` output matches the baseline.
