# Research: sources/linux/arch/riscv/kernel/cpufeature.c

## Purpose
Owns RISC-V ISA extension discovery, validation, normalization, hwcap generation, and cpufeature-driven alternative patch gating for the architecture.

## Important APIs/Data Structures
- Global ISA state: `DECLARE_BITMAP(riscv_isa, RISCV_ISA_EXT_MAX)`, `struct riscv_isainfo hart_isa[NR_CPUS]`, `elf_hwcap`, `thead_vlenb_of`.
- Core query API: `__riscv_isa_extension_available()`, exported via `EXPORT_SYMBOL_GPL`.
- Parsing/resolution: `riscv_parse_isa_string()`, `match_isa_ext()`, `riscv_resolve_isa()`, `riscv_get_isa_ext_data()`.
- Firmware ingestion: `riscv_fill_hwcap_from_isa_string()`, `riscv_fill_cpu_vendor_ext()`, `riscv_fill_vendor_ext_list()`, `riscv_fill_hwcap_from_ext_list()`, `riscv_fill_hwcap()`.
- User/runtime enablement: `riscv_user_isa_enable()`.
- Alternative control: `riscv_cpufeature_patch_check()` and `riscv_cpufeature_patch_func()`.
- Large static extension metadata table `riscv_isa_ext[]` plus many validation callbacks and bundled-extension lists.

## Control Flow
During boot, firmware ISA descriptions are parsed either from modern extension lists or the deprecated `riscv,isa` string fallback. Extension bits first land in per-source bitmaps, then `riscv_resolve_isa()` repeatedly validates them against kernel config and dependency rules until the ISA state stabilizes. The resolved base extensions feed `elf_hwcap`, optional vector setup, vendor-extension bookkeeping, and boot logs describing base ISA letters and ELF capabilities. Later, `riscv_user_isa_enable()` derives per-task `envcfg` policy for cache-block operations, and alternative patching calls `riscv_cpufeature_patch_func()` to decide which cpufeature or vendor-extension instruction alternatives are applicable.

## Dependencies
Depends on ACPI/OF firmware parsing, bitmap and module infrastructure, RISC-V alternative patching, hwprobe/hwcap headers, vector support, vendor extension support, bug mitigations, and user CFI/vector policy helpers.

## Integration Points
This file is the central capability authority for the subset. `cpu.c` uses its extension data for `/proc/cpuinfo`; `bugs.c` and vector code key off extension availability; `patch.c`/alternatives consume its patch callback; user ISA policy and envcfg setup depend on its resolved state.

## Risks
- The extension matrix is large and dependency-heavy; stale validation rules can admit unsupported combinations or reject valid ones.
- Fallback parsing of `riscv,isa` is deprecated and intentionally ignores vendor extensions, so old firmware loses fidelity.
- Heterogeneous vector length handling is explicitly guarded and can force extension disablement when inconsistent across harts.

## Test/Build Signals
- `early_param("riscv_isa_fallback", ...)` is a policy input signal.
- Boot logs printing base ISA extensions and ELF capabilities are direct runtime confirmation.
- `EXPORT_SYMBOL_GPL(__riscv_isa_extension_available)` indicates wide in-kernel reuse and raises the cost of ABI drift.
