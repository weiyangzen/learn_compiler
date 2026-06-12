# Research: sources/linux/arch/x86/include/asm/kmsan.h

## Purpose
Implements x86-specific KMSAN metadata lookups for CPU entry area memory and supplies uninstrumented physical/virtual address validation helpers.

## Important APIs/Data Structures
- Important macros/constants: `_ASM_X86_KMSAN_H`

## Control Flow
Metadata lookup first detects whether an address falls in the CPU entry area and maps it to the corresponding per-CPU shadow/origin backing; physical and virtual validation helpers then replicate raw x86 address-validity logic without calling instrumented code.

## Dependencies
- Direct includes: `<asm/cpu_entry_area.h>`, `<asm/processor.h>`, `<linux/mmzone.h>`.
- Build signal from the file itself: approximately 102 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
Called from the KMSAN metadata lookup path on every instrumented memory access, and therefore kept inline and minimally dependent.

## Risks
The code trades instrumentation recursion safety against normal scheduling guarantees. Mistakes here can recurse into KMSAN, misclassify valid addresses, or point metadata lookups at the wrong per-CPU shadow/origin arrays.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
