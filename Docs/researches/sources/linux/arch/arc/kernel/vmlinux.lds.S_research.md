# Research: sources/linux/arch/arc/kernel/vmlinux.lds.S

## Purpose
Defines the ARC kernel linker layout, including vector placement, ICCM/DCCM-special sections, init/data/text ordering, unwind section retention, and architecture-specific metadata anchors.

## Important APIs/Data Structures
- `SECTIONS` lays out `.vector`, `.text`, `.init.*`, `.eh_frame`, `.arcextmap`, and optional `.text.arcfp`/`.data.arcfp`.
- Exports linker symbols such as `_int_vec_base_lds`, `__init_begin`, `__init_end`, `_text`, `_etext`, `_edata`, `_end`, `__start_unwind`, and `__end_unwind`.
- Rebinds `jiffies` for endianness by aliasing `jiffies_64`.

## Control Flow
- The image starts at `CONFIG_LINUX_LINK_BASE`, places vectors first, then optional ICCM text, init payloads, main text/rodata/rwdata/bss, and finally unwind/debug-related sections.
- When `CONFIG_ARC_DW2_UNWIND` is disabled, `.eh_frame` is discarded; otherwise it is page-aligned and bracketed with exported symbols.

## Dependencies
- Builds on `asm-generic/vmlinux.lds.h` macros plus ARC cache/page/thread constants.
- Must match expectations in memory init, exception entry, and unwind code.

## Integration Points
- `unwind.c` consumes `__start_unwind`/`__end_unwind`.
- Early boot and MM setup use `_text`, `_etext`, `_edata`, `_end`, and vector base symbols.
- ICCM/DCCM-aware code relies on the dedicated `.text.arcfp` and `.data.arcfp` placement.

## Risks
- Section ordering is architecture-critical; moving vectors, initramfs, or unwind sections can break relocation reachability or boot assumptions.
- ICCM/DCCM alignment must match hardware sizing constants exactly.
- Discarding debug/unwind sections under the wrong config would silently cripple diagnostics.

## Test/Build Signals
- Link-time success and correct symbol export are the primary build signals.
- Runtime boot stability, valid exception vectors, and working unwinds validate the layout.
- Conditional retention of `.eh_frame` is directly observable through unwinder functionality.
