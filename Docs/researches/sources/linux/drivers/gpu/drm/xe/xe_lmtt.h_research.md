# Research: sources/linux/drivers/gpu/drm/xe/xe_lmtt.h

## Purpose
`xe_lmtt.h` declares the public Local Memory Translation Table manager API used by SR-IOV PF code.

## Important APIs/Data Structures
The header forward-declares `struct xe_bo`, `struct xe_lmtt`, and `struct xe_lmtt_ops`. Under `CONFIG_PCI_IOV`, it declares initialization, hardware programming, invalidation, page-table preparation, BO population, page dropping, page-table size estimation, and page-size query functions.

## Control Flow
SR-IOV PF flows initialize software state with `xe_lmtt_init()`, program hardware with `xe_lmtt_init_hw()`, allocate per-VF tables with `xe_lmtt_prepare_pages()`, populate backing BOs with `xe_lmtt_populate_pages()`, and release with `xe_lmtt_drop_pages()`.

## Dependencies
The header includes `<linux/types.h>` and is gated by `CONFIG_PCI_IOV`. Only `xe_lmtt_init()` and `xe_lmtt_init_hw()` have no-op stubs when PCI IOV is disabled.

## Integration Points
The API bridges SR-IOV provisioning, hardware reset, and MERT/GT TLB invalidation through the implementation. `xe_lmtt_types.h` provides the concrete manager and ops layout.

## Risks
When `CONFIG_PCI_IOV` is disabled, only a subset of APIs is stubbed. Code calling non-stubbed functions must be compiled only in PCI IOV paths. Callers must respect PF-only and alignment assumptions documented in the implementation.

## Test/Build Signals
PCI IOV builds should link all functions from `xe_lmtt.c`; non-IOV builds should compile initialization callers through stubs. KUnit LMTT tests are included from the implementation when configured.
