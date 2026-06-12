# Research: sources/linux/arch/x86/include/asm/bitops.h

## Purpose
Supplies the x86 implementation of atomic and non-atomic bit manipulation primitives, plus helpers such as bit scanning and Hamming-weight integration.

## Important APIs/Data Structures
Notable macros/constants: `_ASM_X86_BITOPS_H`, `BIT_64`, `RLONG_ADDR`, `WBYTE_ADDR`, `ADDR`, `CONST_MASK_ADDR`, `CONST_MASK`, `arch_xor_unlock_is_negative_byte`, `__ffs`, `ffz`, `ffs`.

## Control Flow
Inline routines choose constant-optimized byte operations versus variable-index bit-test instructions, and pair lock-prefixed read-modify-write instructions with condition-code based result extraction.

## Dependencies
Direct dependencies are `linux/compiler.h`, `asm/alternative.h`, `asm/rmwcc.h`, `asm/barrier.h`, `asm-generic/bitops/fls64.h`, `asm-generic/bitops/sched.h`, `asm/arch_hweight.h`, `asm-generic/bitops/const_hweight.h`, `asm-generic/bitops/instrumented-atomic.h`, `asm-generic/bitops/instrumented-non-atomic.h`. These headers provide the types, config knobs, compiler barriers, or adjacent architecture facilities that this interface builds on. The dependency fan-in is larger than the sample shown here (13 includes total).

## Integration Points
Integration is compile-time oriented: surrounding x86 code includes this file to pick up symbolic constants, feature flags, or layout rules tied to bit manipulation primitives.

## Risks
This header sits on hot concurrency paths. The distinction between atomic and local-only variants is easy to misuse, and ordering assumptions are encoded in inline assembly rather than obvious C control flow.

## Test/Build Signals
Relevant signals are compile-time coupling to 13 include(s), 11 macro/constant definition(s), header size of about 433 line(s). In practice, confidence comes from successful architecture builds that include this header and from any subsystem tests that execute the exposed paths.
