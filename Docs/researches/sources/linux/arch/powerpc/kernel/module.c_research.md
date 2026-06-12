# Research: sources/linux/arch/powerpc/kernel/module.c

## Purpose
Provides the shared PowerPC module finalization step after architecture-specific relocations are complete. Its job is to locate special fixup sections in the loaded ELF image and apply CPU/MMU/firmware/security patching before the module becomes fully live.

## Important APIs/Data Structures
The only substantial helpers are `find_section` and `module_finalize`. `find_section` resolves a named section from the module ELF headers, while `module_finalize` invokes `module_finalize_ftrace` first and then applies a sequence of fixup walkers over sections such as `__ftr_fixup`, `__mmu_ftr_fixup`, `__fw_ftr_fixup`, `__spec_barrier_fixup`, and `__lwsync_fixup`. On PPC64 ELFv1 it also records `.opd` bounds into `me->arch`.

## Control Flow
`module_finalize` starts by letting the 32-bit or 64-bit backend prepare ftrace trampolines. If that succeeds, it searches for each optional fixup section by name and, when present, runs the corresponding patch routine over the in-memory address range. Finally, on ELFv1 systems it captures the module’s function-descriptor table range so later descriptor dereference logic can identify module-owned `.opd` entries.

## Dependencies
Depends on ELF section metadata, the architecture-specific `module_finalize_ftrace` implementation, CPU feature data in `cur_cpu_spec`, firmware feature bitmasks, and text-fixup helpers for feature, speculation-barrier, and `lwsync` patching. It is also ABI-sensitive on PPC64 ELFv1 due to `.opd` handling.

## Integration Points
This file is the common finalization layer used by both `module_32.c` and `module_64.c` after relocation. It integrates with feature-fixup infrastructure shared with built-in kernel text and with later function-descriptor consumers on PPC64.

## Risks
Any failure to run the right fixup over a module leaves the text semantically out of sync with the current CPU or firmware capabilities. Because these fixups patch loaded instructions in place, wrong section discovery or bad section sizes can corrupt module text silently.

## Test/Build Signals
Build signals are the configuration guards around PPC64, ELF ABI v1, and speculation-barrier support. Runtime evidence includes successfully loaded modules whose feature-dependent instructions behave correctly on the current CPU. Regressions usually appear as module load failures, broken ftrace setup, or late crashes in CPU-specific instruction sequences that should have been patched.
