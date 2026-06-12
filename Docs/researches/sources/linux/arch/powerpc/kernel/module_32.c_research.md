# Research: sources/linux/arch/powerpc/kernel/module_32.c

## Purpose
Implements PPC32 module relocation and PLT/trampoline creation for PowerPC kernel modules. It makes 24-bit branch relocations work even when targets are outside direct branch range and sets up ftrace trampolines on 32-bit builds.

## Important APIs/Data Structures
Core helpers are `count_relocs`, `relacmp`, `get_plt_size`, `module_frob_arch_sections`, `do_plt_call`, `apply_relocate_add`, and `module_finalize_ftrace`. The primary data structure is `struct ppc_plt_entry`, which stores a four-instruction far-branch stub (`lis/addi/mtctr/bctr`) in either `.plt` or `.init.plt`.

## Control Flow
Before loading, `module_frob_arch_sections` finds `.plt` and `.init.plt` and resizes them based on sorted relocation tables and the number of unique `R_PPC_REL24` targets. During relocation, `apply_relocate_add` iterates `Elf32_Rela` entries, computes the resolved symbol value plus addend, and handles direct 32-bit, 16-bit, and relative relocations. When a `REL24` target is out of range, it calls `do_plt_call` to find or create a trampoline entry and patches the call site to branch to that PLT slot. `module_finalize_ftrace` pre-allocates stubs to `ftrace_caller` and optionally `ftrace_regs_caller`.

## Dependencies
Depends on ELF relocation metadata, module section layout, instruction patching helpers, `within_module_core()` to choose init vs core PLT, and optional dynamic ftrace support. It assumes PowerPC branch encoding details and the existence of writable trampoline sections in the module image.

## Integration Points
The file is the PPC32 architecture backend used by the generic module loader. It integrates with shared finalization logic in `module.c`, with ftrace trampoline consumers, and with live text patching via `patch_instruction()`.

## Risks
Relocation correctness hinges on precise branch-range checks and exact PLT instruction encoding. If PLT sizing underestimates unique far targets, later relocation will walk past the allocated section. Because call sites are patched in place, any `patch_instruction()` failure leaves partially relocated module text.

## Test/Build Signals
Build signals include the presence of `.plt` and `.init.plt` in module link output and optional `CONFIG_DYNAMIC_FTRACE`. Runtime signals include successful loading of modules with far calls, correct symbol resolution across init/core sections, and valid ftrace trampoline targets. Failures surface as `-ENOEXEC`/`-EFAULT` during module load or broken indirect calls from relocated modules.
