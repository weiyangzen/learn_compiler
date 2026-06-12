# Research: sources/gcc/libobjc/gc.c

## Purpose
`gc.c` provides Objective-C runtime support for Boehm GC integration when `OBJC_WITH_GC` is enabled. Its main job is to derive pointer-layout descriptors from Objective-C ivar type encodings and to let callers toggle whether ivars are visible to the collector.

## Important APIs/Data Structures
The exported entry points are `__objc_generate_gc_type_description` and `class_ivar_set_gcinvisible`. Important helpers include `__objc_gc_setup_array`, `__objc_gc_setup_struct`, `__objc_gc_setup_union`, `__objc_gc_type_description_from_type`, and `__objc_class_structure_encoding`, plus the Boehm types `GC_bitmap` and descriptor returned by `GC_make_descriptor`.

## Control Flow
When GC support is enabled, `__objc_generate_gc_type_description` recursively builds a synthetic aggregate encoding for a class and all superclasses, allocates a bitmap sized to instance pointer slots, and walks the encoding to mark pointer-containing offsets. `class_ivar_set_gcinvisible` finds the named ivar, rewrites its encoded type string to insert or remove the GC-invisible qualifier, and regenerates the class descriptor. When GC is disabled, both exported functions degrade to stubs.

## Dependencies
This file depends on `encoding.c` APIs such as `objc_layout_structure`, `objc_layout_structure_next_member`, `objc_sizeof_type`, `objc_alignof_type`, and `objc_skip_type_qualifiers`. It also depends on Boehm GC headers (`gc/gc.h`, `gc/gc_typed.h`), runtime class metadata from `module-abi-8.h`, and allocation helpers from `memory.c`.

## Integration Points
`memory.c` and `configure.ac` decide whether the GC-enabled path is even compiled and linked. Runtime class objects receive their `gc_object_type` descriptor here, and ivar metadata consumed by reflection or dynamic class construction is rewritten here when callers request `gc_invisible` changes.

## Risks
Descriptor correctness depends entirely on type-encoding fidelity; if encodings are stale or layout parsing diverges from the compiler, the collector can miss pointers or retain non-pointers. The union handling is intentionally conservative and over-approximates pointers, and toggling ivar visibility rewrites type strings dynamically, which can surprise any code caching the original `ivar_type` pointer.

## Test/Build Signals
Build success requires `OBJC_WITH_GC` plus usable Boehm headers and libraries. Runtime verification comes from stable object retention behavior and from regenerated `gc_object_type` descriptors after `class_ivar_set_gcinvisible`; the non-GC build should still link because the stub exports remain available.
