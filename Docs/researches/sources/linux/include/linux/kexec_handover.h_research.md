# Research: sources/linux/include/linux/kexec_handover.h

## Purpose
`kexec_handover.h` declares Kernel Handover (KHO) APIs for preserving and restoring selected memory and metadata across a kexec transition.

## Important APIs and Data Structures
`struct kho_scratch` records preserved scratch physical address and size. `struct kho_vmalloc` is forward-declared for vmalloc preservation. With `CONFIG_KEXEC_HANDOVER`, APIs include enable/boot checks, folio/page/vmalloc preserve and unpreserve helpers, preserved allocation/free/restore helpers, subtree add/remove/retrieve, memory initialization, and `kho_populate()`.

## Control Flow
When enabled, callers preserve memory objects or metadata subtrees before kexec, and restore them in the next kernel using physical addresses or preservation descriptors. `kho_populate()` receives handover FDT and scratch ranges. Without KHO, APIs return false, `-EOPNOTSUPP`, `ERR_PTR(-EOPNOTSUPP)`, `NULL`, or no-op.

## Dependencies
The header depends on errno/err pointer helpers and basic types, with forward declarations for folios, pages, and vmalloc preservation descriptors.

## Integration Points
Kexec image setup, memory management, vmalloc users, and firmware/device-tree handover metadata can integrate with KHO to preserve state across kernel replacement.

## Risks
Disabled configurations must be handled by callers because preservation calls fail. Preserving memory across kernel boundaries is lifetime-sensitive; stale physical addresses or mismatched sizes can corrupt restored state.

## Test/Build Signals
Build signals include `CONFIG_KEXEC_HANDOVER` and disabled stubs. Runtime signals include successful KHO boot detection, preserved page/vmalloc restoration, subtree retrieval, and correct failure handling when unsupported.
