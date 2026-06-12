# Research: sources/linux/arch/s390/kernel/module.c

## Purpose
Implements s390-specific module loading support: relocation planning and application, GOT/PLT synthesis, speculative-branch fixups, stack-protector patching, and allocation of module-local ftrace hotpatch trampolines.

## Important APIs/Data Structures
- Lifecycle hooks: `module_arch_cleanup()`, `module_arch_freeing_init()`, `module_frob_arch_sections()`, `module_finalize()`.
- Relocation engine: `check_rela()`, `apply_rela_bits()`, `apply_rela()`, `__apply_relocate_add()`, `apply_relocate_add()`.
- `struct mod_arch_syminfo` state stored in `me->arch.syminfo` tracks per-symbol GOT/PLT offsets and initialization.
- `PLT_ENTRY_SIZE` and module arch offsets (`got_offset`, `plt_offset`, `got_size`, `plt_size`) define executable-text layout extensions.
- `module_alloc_ftrace_hotpatch_trampolines()` provisions executable trampoline memory for module tracing.

## Control Flow
- Section frobbing scans the symbol table, initializes per-symbol GOT/PLT bookkeeping, walks all RELA sections to determine whether extra GOT/PLT storage is needed, then expands the text memory size accordingly.
- Relocation application computes the relocation target, symbol value, and relocation type, lazily initializes GOT or PLT entries when needed, then writes the encoded value through either `memcpy` for early load or `s390_kernel_write` for live-text mutation.
- `module_finalize()` iterates sections after load and applies alternatives, expoline reversions for indirect/return sections, stack protector patches, and optional ftrace trampoline allocation.
- For expoline-enabled modules with PLT content, it also writes a shared indirect-jump trampoline at the end of the module PLT area.

## Dependencies
- Depends on ELF module loader infrastructure, executable memory allocation, alternative instruction patching, nospec branch rewriting, stack protector patching, and ftrace linker-section definitions.
- Shares relocation semantics with the kexec relocation code but handles a much larger set of relocation classes.

## Integration Points
- Generic module loader calls these hooks during section sizing, relocation, finalization, and cleanup.
- Ftrace module support consumes the allocated trampoline region through `ftrace.c`.
- Security/mitigation subsystems hook in via `apply_alternatives()`, `nospec_revert()`, and `stack_protector_apply()`.

## Risks
- This code rewrites executable module text and synthesizes PLT/GOT content; any encoding error produces module load failures or latent control-flow corruption.
- The relocation engine supports many s390-specific relocation forms, and some paths depend on address-range checks to decide whether PLT indirection is required.
- Module finalization is highly configuration-sensitive; mitigation and tracing options materially change the emitted executable layout.

## Test/Build Signals
- Runtime validation comes from loading modules that use direct calls, GOT/PLT relocations, alternatives, stack protector references, and ftrace.
- Failures usually appear as load-time `-ENOEXEC`, relocation error logs, or crashes when executing module code.
