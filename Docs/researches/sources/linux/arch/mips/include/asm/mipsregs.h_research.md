# Research: sources/linux/arch/mips/include/asm/mipsregs.h

## Purpose
This header is the central MIPS CP0 and low-level register-definition file. It names coprocessor registers for C and assembly, defines fundamental TLB/page-mask bitfields, and supplies numerous architecture constants that other MIPS headers build upon.

## Important APIs/data structures
- CP0 register name macros in assembly and uasm/C forms, such as `CP0_INDEX` / `C0_INDEX`, `CP0_ENTRYHI` / `C0_ENTRYHI`, `CP0_CMGCRBASE`, `CP0_CONFIG*`, and many others.
- Casting helpers `_ULCAST_` and `_U64CAST_`.
- EntryLo flag definitions, `MIPS_GLOBALNUMBER_*`, page-mask constants `PM_*`, and derived defaults `PM_DEFAULT_MASK`, `PM_HUGE_MASK`.
- The file also anchors many later helper macros and inline accessors defined in dependent headers.

## Control flow
There is little direct runtime logic in the visible portion of this file. Its main effect is compile-time:
1. Other architecture code includes `mipsregs.h`.
2. Inline assembly and helper macros use the symbolic CP0 names and bit definitions.
3. MMU, interrupt, cache, and exception code build behavior on top of these constants.

## Dependencies
- Includes `<linux/linkage.h>`, `<linux/types.h>`, `<asm/hazards.h>`, and `<asm/isa-rev.h>`.
- Serves as a foundational dependency for many other MIPS headers in this work item, including `mipsmtregs.h`, `msa.h`, and `octeon/crypto.h`.

## Integration points
- Ubiquitous across the MIPS port: MMU context code, TLB management, exception handlers, MT/MSA helpers, Octeon COP2 helpers, and platform-specific low-level assembly.

## Risks
- This file is effectively architectural bedrock; incorrect constants or register encodings would cascade widely.
- It mixes assembler-facing and C-facing forms, so macro naming consistency is critical.
- Configuration-dependent defaults like `PM_DEFAULT_MASK` and `PM_HUGE_MASK` can produce hard build failures if page-size selections are inconsistent.

## Test/build signals
- Build signal is broad: a very large portion of MIPS code depends on this header compiling correctly.
- Runtime signals span nearly every CP0-mediated subsystem, especially TLB/page-mask handling and low-level exception behavior.
