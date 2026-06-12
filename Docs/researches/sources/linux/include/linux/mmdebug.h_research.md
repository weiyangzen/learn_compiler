# Research: sources/linux/include/linux/mmdebug.h

## Purpose
This header defines VM-specific debug dump declarations and assertion/warning macros. It provides rich diagnostics for pages, folios, VMAs, mm structs, VMA merge state, and VMA iterator trees when debug VM options are enabled.

## Important APIs/data structures
- Dump functions include `dump_page()`, `dump_vma()`, `dump_mm()`, `dump_vmg()`, and `vma_iter_dump_tree()`.
- `VM_BUG_ON*` macros either call `BUG()` with contextual dumps under `CONFIG_DEBUG_VM` or degrade to compile-time expression validation.
- `VM_WARN_ON*` macros emit warnings and contextual dumps under `CONFIG_DEBUG_VM`; once variants use a static once flag.
- `VM_WARN_ON_IRQS_ENABLED()` checks IRQ state when `CONFIG_DEBUG_VM_IRQSOFF` is enabled.
- `VIRTUAL_BUG_ON()` is active under `CONFIG_DEBUG_VIRTUAL`.
- `VM_BUG_ON_PGFLAGS()` is active under `CONFIG_DEBUG_VM_PGFLAGS`.

## Control flow
When debug options are enabled, failing conditions trigger object-specific dump helpers before `BUG()` or `WARN()`. When disabled, macros preserve expression type checking with `BUILD_BUG_ON_INVALID()` while avoiding runtime code. Once warnings track local static state to avoid repeated diagnostics.

## Dependencies
The header depends on generic bug/warn infrastructure and stringification. It forward-declares the MM structures it can dump, avoiding full MM includes.

## Integration points
VM code uses these macros for internal invariants in page, folio, VMA, page-table, and mmap logic. `mmap_lock.h` uses `VM_WARN_ON_ONCE_VMA()` in lock assertions. The dump functions are implemented elsewhere in MM debug code.

## Risks
Debug-only macros can hide runtime checks in non-debug builds, so they must not be used for required validation or recovery. Dumping potentially unstable structures requires correct locking by callers. `BUG()` paths are intentionally fatal and should be reserved for invariants that cannot be recovered.

## Test/build signals
Build with `CONFIG_DEBUG_VM`, `CONFIG_DEBUG_VM_IRQSOFF`, `CONFIG_DEBUG_VIRTUAL`, and `CONFIG_DEBUG_VM_PGFLAGS`. Runtime signals include useful dumps on injected VM invariant failures, no side effects in non-debug builds, and lock/IRQ warnings firing only under the intended configs.
