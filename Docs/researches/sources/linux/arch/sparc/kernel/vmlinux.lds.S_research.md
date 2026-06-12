# Research: sources/linux/arch/sparc/kernel/vmlinux.lds.S

## Purpose
This is the SPARC kernel linker script. It defines the final image layout for SPARC32 and SPARC64, including text/data/init placement, special patch sections, per-CPU data, and debug/discard handling.

## Important APIs/Data Structures
- Entry and layout symbols: `ENTRY(_start)`, `_text`, `_etext`, `_sdata`, `_edata`, `__init_begin`, `__init_end`, and `_end`.
- SPARC64-only fixed-address symbols include `swapper_pg_dir` and the assertion on `swapper_tsb`.
- Special sections include `.tsb_*_patch`, `.sun4v_*_patch`, `.sun_m7_*_patch`, `.popc_*_patch`, `.pause_3insn_patch`, `.pud_huge_patch`, and `.fast_win_ctrl_1insn_patch`.

## Control Flow
- The script selects architecture/output format, assigns initial load address, emits core text/rodata/data/init/BSS, and then preserves architecture-specific patch sections for runtime instruction patching.
- Standard generic macros from `asm-generic/vmlinux.lds.h` populate scheduler, lock, kprobe, irq, init, percpu, exit, debug, and module metadata sections.

## Dependencies
- Depends on generic linker-script macros plus SPARC page and thread sizing.
- Runtime patching code elsewhere expects the special section boundary symbols emitted here.

## Integration Points
- `tsb.S`, trap code, CPU feature patching, and fast-window control logic all rely on the section markers defined here.
- `_start` from the trap/startup assembly must match this script's entry symbol.

## Risks
- Address assertions and fixed placements are part of the early boot contract; moving them can break pre-MMU assembly.
- Omitting a patch section here would silently drop runtime patch records from assembly files.

## Test/Build Signals
- The `ASSERT((swapper_tsb == 0x0000000000408000), ...)` is a direct build-time guard against early-assembly growth.
- Separate `OUTPUT_FORMAT` and `ENTRY` branches make this a key split point between SPARC32 and SPARC64 kernels.

