# Research: sources/linux/kernel/cfi.c

## Purpose

`cfi.c` handles Clang Control Flow Integrity failure reporting and, when architecture support is enabled, identifies kernel CFI trap sites. It also defines CFI type hash variables used by BPF JIT code so indirectly callable BPF entry points can be checked against expected function types.

## Important APIs and Data Structures

- `cfi_warn` is a `__ro_after_init` boolean initialized from `CONFIG_CFI_PERMISSIVE`; it selects warning behavior versus fatal bug behavior.
- `report_cfi_failure()` logs the failing call site, optional target, and expected type hash, then returns either `BUG_TRAP_TYPE_WARN` or `BUG_TRAP_TYPE_BUG`.
- `DEFINE_CFI_TYPE(cfi_bpf_hash, __bpf_prog_runX)` and `DEFINE_CFI_TYPE(cfi_bpf_subprog_hash, __bpf_callback_fn)` emit type hash symbols for `bpf_func_t` and `bpf_callback_t` compatible indirect calls.
- Under `CONFIG_ARCH_USES_CFI_TRAPS`, `trap_address()`, `is_trap()`, and `is_cfi_trap()` decode and search `__kcfi_traps` entries.
- Under `CONFIG_MODULES`, `module_cfi_finalize()` records a module's `__kcfi_traps` section range in `struct module`.

Key data inputs are `struct pt_regs`, CFI type ids, `s32` trap entries, ELF headers/section headers, and module trap range fields.

## Control Flow

On CFI failure, `report_cfi_failure()` prints either a target-aware message or a no-target message. If permissive CFI is active, it emits a kernel warning through `__warn()` and reports a warning trap type. Otherwise it reports a bug trap type so the architecture trap path can treat the failure as fatal.

For trap lookup, `is_cfi_trap()` first scans the built-in kernel `__start___kcfi_traps` to `__stop___kcfi_traps` range. Each entry is a signed relative offset; `trap_address()` adds the offset to the entry address to recover the actual trap address. If no built-in trap matches, module support checks the owning module under RCU and scans that module's recorded trap range.

`module_cfi_finalize()` runs during module finalization. It scans ELF sections by name, finds `__kcfi_traps`, and stores the section address and end address in the module for later `is_cfi_trap()` checks.

## Dependencies

The file depends on `<linux/cfi.h>` and `<linux/cfi_types.h>` for CFI declarations, `<linux/bpf.h>` for BPF function pointer types, architecture trap support controlled by `CONFIG_ARCH_USES_CFI_TRAPS`, and module metadata controlled by `CONFIG_MODULES`.

When module trap support is enabled, it depends on ELF section names, module address lookup through `__module_address()`, and RCU protection. The BPF CFI hashes depend on the declared prototype compatibility of the synthetic `__bpf_prog_runX` and `__bpf_callback_fn` externs.

## Integration Points

`report_cfi_failure()` is called by architecture/compiler CFI failure paths. Its return value integrates with the kernel bug trap handling path.

The BPF hash symbols integrate with architecture-specific BPF JIT implementations that need a CFI-compatible type hash for generated code. The trap-scanning functions integrate with kernel text and module loading so trap handlers can distinguish CFI traps from other fault sites.

## Risks

- If `cfi_warn` is set permissively, CFI violations become warnings rather than fatal bugs, which is useful for diagnosis but weaker for enforcement.
- Trap decoding assumes the `__kcfi_traps` section stores signed relative offsets from each entry; mismatched toolchain or linker behavior would break lookup.
- Module support relies on exact `__kcfi_traps` section naming and valid section address/size data.
- BPF CFI hashes are only correct if the synthetic extern declarations continue to match the actual callable BPF function pointer types.

## Test and Build Signals

- Build coverage should include CFI-enabled configurations, permissive and non-permissive CFI, `CONFIG_ARCH_USES_CFI_TRAPS`, and module-enabled builds.
- A CFI failure injection or architecture trap test should confirm `report_cfi_failure()` returns warn versus bug according to `cfi_warn`.
- Module-loading tests with a `__kcfi_traps` section should confirm `module_cfi_finalize()` populates module trap bounds and `is_cfi_trap()` recognizes module trap addresses.
- BPF JIT builds should resolve `cfi_bpf_hash` and `cfi_bpf_subprog_hash`.
