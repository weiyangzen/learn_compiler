# Research: sources/linux/arch/alpha/include/asm/elf.h

## Purpose
This header defines Alpha ELF ABI details for executable loading, relocation handling, core dumps, hardware capability reporting, and dynamic-loader auxiliary vector contents.

## Important APIs/data structures
- Alpha relocation and flag constants (`R_ALPHA_*`, `SHF_ALPHA_GPREL`, `EF_ALPHA_32BIT`, `STO_ALPHA_*`).
- ELF register-set typedefs: `elf_greg_t`, `elf_gregset_t`, `elf_fpreg_t`, `elf_fpregset_t`.
- Architecture checks and loader constants: `elf_check_arch`, `ELF_CLASS`, `ELF_DATA`, `ELF_ARCH`, `ELF_EXEC_PAGESIZE`, `ELF_ET_DYN_BASE`.
- Core-dump hooks: `dump_elf_thread`, `dump_elf_task`, `ELF_CORE_COPY_REGS`, `ELF_CORE_COPY_TASK_REGS`.
- Runtime-reporting macros: `ELF_HWCAP`, `ELF_PLATFORM`, and `ARCH_DLINFO` with cache-shape aux vector entries.
- External cache-shape variables `alpha_l1i_cacheshape`, `alpha_l1d_cacheshape`, `alpha_l2_cacheshape`, `alpha_l3_cacheshape`.

## Control flow
Most content is declarative. `ELF_PLATFORM` chooses an optimization string based on `implver()` and `amask(AMASK_CIX)`, while `ARCH_DLINFO` emits Alpha-specific auxiliary vector entries during exec. Core-dump copy macros delegate to Alpha register-linearization helpers.

## Dependencies
- `asm/auxvec.h`, `asm/special_insns.h`, task/register/thread structures, and generic ELF loader/core-dump infrastructure.

## Integration points
- Used by the Alpha exec loader, module/linker logic, dynamic loader interaction, and core-dump generation.
- Bridges CPU implementation detection with userspace loader optimization choices.

## Risks
- ABI constants must remain stable; mistakes here affect executable compatibility.
- `ELF_PLATFORM` compresses CPU feature detection into a small string taxonomy, so changes in implementation semantics require care.

## Test/build signals
- Build signal is successful exec/core-dump subsystem compilation for Alpha.
- Runtime signals include correct loading of Alpha ELF binaries, correct auxv contents, and usable Alpha core dumps.
