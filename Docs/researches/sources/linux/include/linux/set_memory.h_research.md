# Research: sources/linux/include/linux/set_memory.h

## Purpose
`set_memory.h` provides generic declarations or fallback stubs for changing kernel memory attributes: read-only/read-write, executable/non-executable, direct-map validity, machine-check nospec handling, and encrypted/decrypted state. It lets callers compile across architectures whether or not the architecture supports each operation.

## Important APIs/data structures
- When `CONFIG_ARCH_HAS_SET_MEMORY` is enabled, architecture implementations are included from `asm/set_memory.h`; otherwise `set_memory_ro()`, `set_memory_rw()`, `set_memory_x()`, and `set_memory_nx()` are no-op success stubs.
- `set_memory_rox()` composes `set_memory_ro()` followed by `set_memory_x()` unless an architecture supplies its own version.
- Direct-map helpers include `set_direct_map_invalid_noflush()`, `set_direct_map_default_noflush()`, `set_direct_map_valid_noflush()`, `kernel_page_present()`, and optional `can_set_direct_map()`.
- x86-64 exposes `set_mce_nospec()` and `clear_mce_nospec()`; other architectures get no-op stubs.
- Memory encryption fallback functions are `set_memory_encrypted()` and `set_memory_decrypted()`.

## Control flow
The main inline control flow is `set_memory_rox()`: mark pages read-only first, return immediately on failure, then mark them executable. Other functions are either architecture implementations or feature-gated stubs returning success, false absence, or true presence depending on the query.

## Dependencies
The header conditionally depends on `asm/set_memory.h` and references `struct page`. Configuration symbols control whether real implementations or stubs are visible: `CONFIG_ARCH_HAS_SET_MEMORY`, `CONFIG_ARCH_HAS_SET_DIRECT_MAP`, `CONFIG_X86_64`, and `CONFIG_ARCH_HAS_MEM_ENCRYPT`.

## Integration points
Callers in module loading, text patching, BPF/JIT, memory hotplug, confidential computing, and hardening code can use this header without open-coding per-architecture availability. Direct-map functions integrate with page allocator and memory isolation paths.

## Risks
Fallback stubs returning success mean callers cannot infer that attributes actually changed unless the relevant architecture capability exists. `set_memory_rox()` can leave memory read-only if the executable step fails after the read-only step succeeds. Direct-map `noflush` names imply TLB/cache maintenance is handled elsewhere.

## Test/build signals
Build matrix coverage across architectures and configuration symbols is the main signal. Runtime validation should verify actual PTE attribute changes on architectures with implementations, no-op behavior on unsupported builds, direct-map transitions with required flushing, and x86 machine-check nospec paths when applicable.
