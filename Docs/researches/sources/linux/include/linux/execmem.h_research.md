# Research: sources/linux/include/linux/execmem.h

## Purpose
Defines the architecture-parameterized executable memory allocation API for modules, kprobes, ftrace, BPF, and related code/data sections.

## Important APIs/Data Structures
`enum execmem_type` identifies allocation users. `enum execmem_range_flags` marks KASAN shadow and ROX-cache behavior. `struct execmem_range` describes address limits, fallback range, page protections, alignment, and flags. `struct execmem_info` holds per-type ranges. APIs include `execmem_arch_setup()`, `execmem_alloc()`, `execmem_alloc_rw()`, `execmem_free()`, `execmem_vmap()`, `execmem_is_rox()`, `execmem_init()`, and ROX helpers `execmem_fill_trapping_insns()`/`execmem_restore_rox()`.

## Control Flow
Architecture setup supplies or defaults executable memory ranges. Subsystems request memory by type; allocation applies type-specific placement/protection/alignment. Writable allocation variants let callers patch code before restoring ROX permissions where supported.

## Dependencies
Includes types, module loader, cleanup helpers, optional KASAN headers, MMU-only vmalloc structures, and architecture config symbols.

## Integration Points
Used by module loading, BPF JIT, ftrace, kprobes, KASAN shadow allocation, and architecture memory-protection code.

## Risks
W^X/ROX semantics are security-critical. KASAN alignment changes module alignment. Architectures using ROX cache must provide trap-fill behavior. Late initialization config affects when allocations are ready.

## Test/Build Signals
Signals include module load/unload, BPF/ftrace/kprobe allocation tests, ROX permission restoration checks, KASAN builds, and architecture-specific execmem range validation.
