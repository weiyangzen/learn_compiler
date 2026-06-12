# Research: sources/linux/arch/loongarch/include/asm/alternative.h

## Purpose
This header defines the C and inline-assembly interface for LoongArch alternative instruction patching. It lets the architecture encode original instructions, replacement sequences, and feature-bit metadata so the kernel can patch instructions at runtime for supported CPUs.

## Important APIs/Data Structures
The central data structure is `struct alt_instr`, and the main macros are `OLDINSTR`, `OLDINSTR_2`, `ALTINSTR_ENTRY`, `ALTINSTR_REPLACEMENT`, `ALTERNATIVE`, and `ALTERNATIVE_2`. Supporting string-label macros like `b_replacement(num)`, `e_replacement(num)`, `alt_slen`, and `alt_rlen(num)` define the encoded section metadata.

## Control Flow
At build time, macro expansion emits the original instruction stream plus `.altinstructions` metadata and replacement payloads in a secondary section. At runtime, the architecture alternative-patching code can scan those records and overwrite the original instructions if the corresponding feature is present.

## Dependencies
It depends on generic Linux types and stringification helpers plus `<asm/asm.h>`. The feature constants used by callers must align with the CPU capability enumeration and the runtime patcher implementation elsewhere in the architecture.

## Integration Points
This header complements `alternative-asm.h`, allowing both C-inline assembly and pure assembly users to participate in the same alternative-patching mechanism. It also depends on build flags and CPU feature symbols configured through the main LoongArch Kconfig.

## Risks
Alternative instruction patching is correctness-critical because it mutates executable text after boot. Metadata drift, wrong replacement lengths, or incorrect feature-bit use can create illegal instructions or subtle misexecution that only appears on certain CPUs.

## Test/Build Signals
The main build signal is that users of `ALTERNATIVE` macros compile and the expected `.altinstructions` sections appear. Runtime validation requires exercising systems with and without the targeted CPU features and confirming the patcher selects the correct replacement path.
