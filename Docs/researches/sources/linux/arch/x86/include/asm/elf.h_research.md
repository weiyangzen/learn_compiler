# Research: sources/linux/arch/x86/include/asm/elf.h

## Purpose
Defines x86 ELF ABI glue for exec, core dumps, relocation constants, hardware capability export, personality setup, and VDSO page installation.

## Important APIs/Data Structures
Key callable interfaces: `compat_start_thread`, `set_personality_ia32`, `set_personality_64bit`, `mmap_address_hint_valid`, `arch_setup_additional_pages`, `compat_arch_setup_additional_pages`, `arch_syscall_is_vdso_sigreturn`. Important types or enums: `user_regs_struct`, `user_i387_struct`, `pt_regs`, `thread_struct`, `task_struct`, `linux_binprm`, `align_flags`, `va_alignment`. Notable macros/constants: `_ASM_X86_ELF_H`, `ELF_NGREG`, `R_386_NONE`, `R_386_32`, `R_386_PC32`, `R_386_GOT32`, `R_386_PLT32`, `R_386_COPY`, `R_386_GLOB_DAT`, `R_386_JMP_SLOT`, `R_386_RELATIVE`, `R_386_GOTOFF`.

## Control Flow
Control flow is mostly macro-driven. Exec code uses the header to validate ELF machine types, initialize registers for 32-bit or 64-bit tasks, copy register state into core dumps, and select platform/personality behavior.

## Dependencies
Direct dependencies are `linux/thread_info.h`, `asm/ia32.h`, `asm/ptrace.h`, `asm/user.h`, `asm/auxvec.h`, `asm/fsgsbase.h`, `asm/vdso.h`, `asm/processor.h`, `asm/desc.h`. These headers provide the types, config knobs, compiler barriers, or adjacent architecture facilities that this interface builds on.

## Integration Points
Integration happens through inlining or external implementation of the declared helpers. Any x86 code that needs ELF ABI and execution metadata includes this header and then calls or expands the exported names directly.

## Risks
ELF ABI mistakes surface as process startup failures, incorrect core dumps, or broken compatibility execution.

## Test/Build Signals
Relevant signals are compile-time coupling to 9 include(s), 7 declared or inline API surface(s), 76 macro/constant definition(s), header size of about 392 line(s). In practice, confidence comes from successful architecture builds that include this header and from any subsystem tests that execute the exposed paths.
