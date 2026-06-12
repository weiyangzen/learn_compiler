# Research: sources/linux/arch/arc/include/asm/kprobes.h

## Purpose
Declares the ARC architecture interface built around `arch_specific_insn`, `prev_kprobe`, `UNIMP_S_INSTRUCTION`, and `TRAP_S_2_INSTRUCTION`.

## Important APIs/Data Structures
- Data structures such as `struct arch_specific_insn`, `struct prev_kprobe`, and `struct kprobe_ctlblk`: describe hardware state or architecture-owned metadata layouts.
- Macros/constants such as `UNIMP_S_INSTRUCTION`, `TRAP_S_2_INSTRUCTION`, `MAX_INSN_SIZE`, `MAX_STACK_SIZE`, `flush_insn_slot`, and `kretprobe_blacklist_size`: compile-time contract exported by this header.
- Included headers `asm-generic/kprobes.h`: upstream contracts this header extends or wraps.

## Control Flow
This header is controlled primarily at compile time. Preprocessor conditionals such as `CONFIG_KPROBES` select which macros, structures, or helper declarations become visible to the including translation unit.

## Dependencies
- Header dependencies: `asm-generic/kprobes.h`.
- Configuration coupling: `CONFIG_KPROBES`.

## Integration Points
This header integrates by defining the compile-time contract used by includers through `struct arch_specific_insn`, `struct prev_kprobe`, `UNIMP_S_INSTRUCTION`, `TRAP_S_2_INSTRUCTION`, and `MAX_INSN_SIZE`.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- Compile-time variability is visible through `CONFIG_KPROBES`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
