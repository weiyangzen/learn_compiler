# Research: sources/linux/arch/powerpc/kvm/book3s_exports.c

## Purpose

`book3s_exports.c` is a narrow symbol-export shim. It makes the Book3S guest entry trampolines visible across linkage boundaries so other KVM PowerPC components, including module-backed assembly entry code, can reference them under the appropriate build configuration.

## Important APIs And Data Structures

- `EXPORT_SYMBOL_GPL(kvmppc_hv_entry_trampoline)`: exports the hypervisor-mode entry trampoline when `CONFIG_KVM_BOOK3S_HV_POSSIBLE` is enabled.
- `EXPORT_SYMBOL_GPL(kvmppc_entry_trampoline)`: exports the PR-mode entry trampoline when `CONFIG_KVM_BOOK3S_PR_POSSIBLE` is enabled.
- No new data structures are defined here; the file only participates in the kernel symbol table.

## Control Flow

- There is no runtime control flow beyond normal module/linker symbol resolution.
- At build time, preprocessor guards select which trampoline symbols are exported.
- At load and call time, consumers resolve these symbols through the normal GPL-only export mechanism.

## Dependencies

- `linux/export.h` for `EXPORT_SYMBOL_GPL`.
- `asm/kvm_ppc.h` and `asm/kvm_book3s.h` for the declarations of the trampoline symbols.
- Kernel configuration symbols `CONFIG_KVM_BOOK3S_HV_POSSIBLE` and `CONFIG_KVM_BOOK3S_PR_POSSIBLE`.

## Integration Points

- Couples low-level entry trampoline implementations with the rest of the Book3S KVM stack.
- Supports split code organization where trampoline definitions live in one compilation unit and callers or module glue live elsewhere.
- The exports are specifically GPL-scoped, so only GPL-compatible kernel code can link against them.

## Risks

- The file is small, but incorrect configuration guards would cause unresolved symbols or export symbols that do not exist in a given build.
- Because it exports entry trampolines, symbol/name drift between declarations and actual assembly/C implementations would break guest entry at module load or link time.
- There is no functional fallback in this file; its value is binary: the symbol is exported or it is not.

## Test/Build Signals

- The primary signal is successful kernel build/link under both HV-capable and PR-capable configurations.
- Absence of runtime logic means regressions are likely to appear as compile-time or module-load-time failures rather than semantic misbehavior.
- The `EXPORT_SYMBOL_GPL` usage indicates this file participates in kernel module ABI boundaries, which is a build integration checkpoint rather than a runtime test surface.
