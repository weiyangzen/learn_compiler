# Research: sources/linux/arch/riscv/kernel/alternative.c

## Purpose
Applies RISC-V alternative instruction patching for CPU features and vendor errata at boot, for the vDSO image, and for loadable modules.

## Important APIs/Data Structures
- Callable helpers and entry points include `riscv_fill_cpu_mfr_info`, `riscv_instruction_at`, `riscv_alternative_fix_auipc_jalr`, `riscv_alternative_fix_jal`, `riscv_alternative_fix_offsets`, `_apply_alternatives`.
- Key types or ABI containers include `struct cpu_manufacturer_info_t`, `struct alt_entry`.

## Control Flow
`_apply_alternatives()` chooses a vendor patch function, always runs the generic CPU-feature patcher, and then optionally runs vendor errata patching. Helper routines such as `riscv_alternative_fix_offsets()`, `riscv_alternative_fix_auipc_jalr()`, and `riscv_alternative_fix_jal()` repair relative control-flow encodings inside copied alternative blocks before `patch_text_nosync()` writes the final instructions. Public entry points split the work into `apply_early_boot_alternatives()`, `apply_boot_alternatives()`, and `apply_module_alternatives()`.

## Dependencies
- Explicit includes: `linux/init.h`, `linux/module.h`, `linux/cpu.h`, `linux/uaccess.h`, `asm/alternative.h`, `asm/module.h`, `asm/sections.h`, `asm/vdso.h`, `asm/vendorid_list.h`, `asm/sbi.h`.
- Compile-time behavior is gated by `CONFIG_RISCV_M_MODE`, `CONFIG_ERRATA_ANDES`, `CONFIG_ERRATA_MIPS`, `CONFIG_ERRATA_SIFIVE`, `CONFIG_ERRATA_THEAD`, `CONFIG_MMU`, `CONFIG_RISCV_ALTERNATIVE_EARLY`, `CONFIG_MODULES`.

## Integration Points
Consumes `.alternative` sections emitted by assembly/macros, touches the vDSO image through `find_section()`, and relies on text-patching helpers plus vendor errata implementations declared in neighboring headers.

## Risks
Instruction-decoding mistakes or offset-fixup bugs can patch the wrong destination and break boot irrecoverably. Early-boot execution is especially fragile because it runs with MMU-off constraints and custom compile flags.

## Test/Build Signals
Built only with `CONFIG_RISCV_ALTERNATIVE`; `arch/riscv/kernel/Makefile` also assigns special `-mcmodel=medany`, `-fno-pie`, and no-ftrace/no-kasan/no-fortify settings for the early patching path.
