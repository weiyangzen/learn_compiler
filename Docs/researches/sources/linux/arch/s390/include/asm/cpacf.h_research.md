# Research: sources/linux/arch/s390/include/asm/cpacf.h

## Purpose
Wraps the CP Assist for Cryptographic Functions instruction set, feature queries, and operation codes. Consumers use it to discover and execute hardware crypto without open-coding instruction formats.

## Important APIs/Data Structures
- `union register_pair`: named data layout or tagged type defined here and consumed by other s390 code.
- `__cpacf_bad_opcode()`: visible helper or internal step that shapes how callers use this file.
- `__cpacf_query_rre()`: visible helper or internal step that shapes how callers use this file.
- `__cpacf_query_rrf()`: visible helper or internal step that shapes how callers use this file.
- `__cpacf_query_insn()`: visible helper or internal step that shapes how callers use this file.
- `__cpacf_query()`: visible helper or internal step that shapes how callers use this file.
- `memset()`: visible helper or internal step that shapes how callers use this file.
- `_ASM_S390_CPACF_H`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<asm/facility.h>`, `<linux/kmsan-checks.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `__cpacf_bad_opcode`, `__cpacf_query_rre`, `__cpacf_query_rrf`, `__cpacf_query_insn`, `union register_pair`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- Hardware capability probing and instruction wrappers must handle unavailable facilities safely.
- Incorrect buffer-size, alignment, or register conventions can corrupt cryptographic operations or misreport entropy support.
- The code path is performance sensitive, so fixes must balance correctness against inlining and instruction selection.

## Test/Build Signals
Compile-time signal is the macro surface, especially `_ASM_S390_CPACF_H`, `CPACF_KMAC`, `CPACF_KM`, `CPACF_KMC`. Structure layout is part of the validation story because consumers compile against these exact field definitions. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
