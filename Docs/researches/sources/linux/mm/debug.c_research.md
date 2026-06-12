# Research: sources/linux/mm/debug.c

## Purpose
This file provides memory-management debug dump helpers for pages, folios, VMAs, mm structs, and VMA merge state. It also implements page-struct poisoning control through the `vm_debug` boot option under `CONFIG_DEBUG_VM`.

## Important APIs/Data Structures
- Exported flag-name arrays: `pageflag_names`, `gfpflag_names`, `vmaflag_names`, and `migrate_reason_names`.
- `dump_page()` prints page/folio metadata, raw page bytes, mapping information, page owner information, and the caller-supplied reason.
- Under `CONFIG_DEBUG_VM`, `dump_vma()`, `dump_mm()`, and `dump_vmg()` print detailed virtual memory state.
- `page_init_poison()` fills page structs with `PAGE_POISON_PATTERN` when enabled.
- `vma_iter_dump_tree()` dumps maple-tree iterator state under `CONFIG_DEBUG_VM_MAPLE_TREE`.

## Control Flow
`dump_page()` handles poisoned pages specially, otherwise snapshots the page/folio and sends details to `__dump_folio()`. VMA and mm dump helpers print fixed sets of fields guarded by configuration options. `setup_vm_debug()` parses the `vm_debug` boot option and controls page initialization poisoning. The maple tree dump helper compiles to a real dump only when the debug maple-tree option is enabled.

## Dependencies
The file depends on core MM structures, trace flag definitions, migration trace definitions, memcg optional fields, page owner dumping, ctype parsing, maple-tree debug support, and `internal.h` helpers such as `snapshot_page()`.

## Integration Points
These exported dump functions are used by MM assertions, diagnostics, and fault/debug paths across the kernel. Trace-print flag arrays integrate with trace formatting. `page_init_poison()` is used during page-struct initialization when debug VM support is present.

## Risks
Dump helpers intentionally read potentially racing MM state without full synchronization, so output is diagnostic rather than authoritative. The functions print raw kernel pointers and raw memory words, which is appropriate for privileged debugging but sensitive. Configuration guards mean callers must account for helpers that only exist under `CONFIG_DEBUG_VM`.

## Test/Build Signals
Build signals include exported symbols for `dump_page`, and conditional exports for `dump_vma`, `dump_mm`, and `dump_vmg`. Runtime signals are kernel log output after debug calls or boot-option parsing messages for `vm_debug`. There is no direct KUnit coverage in the listed files.
