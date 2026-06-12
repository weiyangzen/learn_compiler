# Research: sources/linux/arch/s390/include/asm/module.h

## Purpose
Defines the s390-specific per-module metadata needed for GOT/PLT management and optional ftrace hotpatch trampolines.

## Important APIs/data structures
The main types are `struct mod_arch_syminfo` and `struct mod_arch_specific`. The helper `find_section()` searches an ELF object’s section headers by name.

## Control flow
There is no runtime control beyond `find_section()`, which walks the ELF section table comparing names from the section-string table. The structures themselves are filled by module loader code to remember GOT/PLT offsets, sizes, symbol metadata, and optional trampoline allocation ranges.

## Dependencies
Depends on `asm-generic/module.h` and, when function tracing is enabled, on the trampoline layout implied by the ftrace headers.

## Integration points
Used by the s390 module loader/relocation code and by function-tracing hotpatch logic for per-module trampoline management.

## Risks
Module relocation on s390 depends on correct GOT/PLT accounting. If offsets or initialization flags drift from loader behavior, module symbols can resolve incorrectly or tracing patch space can overlap other module text/data.

## Test/build signals
Signals come from successful module load/unload, relocation, and tracing enablement for modules. `find_section()` is simple but important because many loader paths depend on accurate section discovery.
