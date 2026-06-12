# Research: sources/linux/arch/powerpc/kernel/vmlinux.lds.S

## Purpose
This is the PowerPC kernel linker script fragment that defines the final `vmlinux` layout, with special handling for fixed exception-vector regions, architecture-specific fixup tables, GOT/TOC placement, strict RWX boundaries, and other PowerPC-only sections.

## Important APIs/Data Structures
- Macros `SOFT_MASK_TABLE()` and `RESTART_TABLE()` create named linker tables and start/stop symbols.
- `ENTRY(_stext)` sets the kernel entry symbol.
- The script places `.head.text`, `.text`, `RO_DATA`, TOC/GOT sections, many speculative-execution and entry-flush fixup ranges, and the strict alignment boundary marking `__init_begin`.
- It defines PowerPC-specific symbols such as `__head_end`, `__start___soft_mask_table`, `__start___uaccess_flush_fixup`, and many more used elsewhere in the architecture.

## Control Flow
As a linker script, it controls build-time section ordering rather than runtime flow. It first anchors text at `KERNELBASE`, keeps special early-head sections contiguous, then lays out main text, read-only data, ABI-specific linkage sections, mitigation/fixup tables, and finally transitions to the init region at a strict alignment boundary.

## Dependencies
- Shared kernel linker macros from `asm-generic/vmlinux.lds.h`.
- PowerPC page/cache/thread constants and many section names emitted by architecture assembly/C code.

## Integration Points
- Governs placement expected by exception-vector code, PACA/head code, speculation mitigations, restart/soft-mask tables, and kexec/crash consumers of linker symbols like `_stext` and `_end`.
- The main kernel build depends on these addresses and symbols being stable.

## Risks
- Linker-script changes can cause non-obvious boot or exception-entry failures because fixed offsets and section adjacency matter on PowerPC.
- The file mixes 32-bit and 64-bit ABI-specific placement rules, so regressions can be architecture-subset specific.

## Test/Build Signals
- Pure build-time artifact with strong indirect runtime effects.
- Successful boot, exception entry, mitigation patching, and symbol consumers like kexec are the practical validation signals.
