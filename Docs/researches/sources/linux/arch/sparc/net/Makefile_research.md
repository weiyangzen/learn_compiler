# Research: sources/linux/arch/sparc/net/Makefile

## Purpose
Declares which SPARC networking JIT objects are built when `CONFIG_BPF_JIT` is enabled.

## Important APIs/Data Structures
- Build graph entries: `bpf_jit_comp_$(BITS).o` for both word sizes and `bpf_jit_asm_32.o` only when `BITS=32`.

## Control Flow
- Kbuild expands `$(BITS)` to select either the 32-bit or 64-bit compiler backend.
- A conditional block adds the assembly helper object only for the 32-bit JIT backend.

## Dependencies
- Depends on the arch-wide `BITS` variable and `CONFIG_BPF_JIT` configuration symbol.

## Integration Points
- Connects the SPARC-specific BPF JIT sources to the kernel build when packet-filter JIT support is requested.

## Risks
- A wrong object selection here silently drops the needed backend or helper stubs for one ABI.

## Test/Build Signals
- Build signals are the presence of the expected JIT objects in SPARC kernel builds with `CONFIG_BPF_JIT=y`.
