# Research: sources/linux/arch/arm64/kernel/probes/Makefile

## Purpose
- Declares the arm64 probe-support object composition for kprobes and uprobes.
- Encodes which decoder/simulator helpers are shared between kernel and user probing support.

## Important APIs/Data Structures
- `obj-$(CONFIG_KPROBES)`: builds `kprobes.o`, `decode-insn.o`, `kprobes_trampoline.o`, and `simulate-insn.o`.
- `obj-$(CONFIG_UPROBES)`: builds `uprobes.o` plus shared `decode-insn.o` and `simulate-insn.o`.

## Control Flow
- No runtime control flow; Kbuild includes the relevant objects based on configuration symbols.
- Shared instruction decoding and simulation are linked into both probe subsystems, while kretprobe trampoline support is kprobes-only.

## Dependencies
- Depends on Kconfig symbols `CONFIG_KPROBES` and `CONFIG_UPROBES`.
- Assumes the source files provide compatible exported symbols and no conflicting duplicate objects across the two groups.

## Integration Points
- Connects the architecture-specific probe implementation to generic kernel build logic.
- Makes clear that instruction decode/simulate are the common substrate for both kernel-text and user-text probing.

## Risks
- Misdeclared object lists would manifest as missing symbols or duplicated logic at link time.
- Shared helper reuse means API changes in `decode-insn.*` or `simulate-insn.*` impact both kprobes and uprobes simultaneously.

## Test/Build Signals
- Build success under `CONFIG_KPROBES` and `CONFIG_UPROBES` is the direct signal this file is correct.
- Link-time failures are the likely detection mode for dependency drift.

