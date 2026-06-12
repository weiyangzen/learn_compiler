# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/base.h

## Purpose
This header declares NV50 base-channel constructors and common helper functions shared by primary-plane implementations across display class generations.

## Important APIs/Data Structures
- Constructors include `base507c_new()`, `base827c_new()`, `base907c_new()`, `base917c_new()`, and generic `nv50_base_new()`.
- `base507c_new_()` is the shared constructor taking a function table, format list, class id, and interlock data.
- Shared helpers include acquire/release, semaphore set/clear, input/output LUT set/clear, and the exported `base507c_format[]` and `base907c` function table.

## Control Flow
The header does not execute code. It enables newer base implementations to reuse the 507c constructor and selected common operations while replacing generation-specific image, LUT, or CSC emitters.

## Dependencies
It includes `wndw.h`, which defines `struct nv50_wndw`, `struct nv50_wndw_func`, and `struct nv50_wndw_atom` used by all declarations.

## Integration Points
`base.c` uses the constructors declared here for class dispatch. Versioned base files share helpers declared here to keep method emission consistent across generations.

## Risks
Because the header exposes common helpers used by multiple class files, changing a prototype or semantic can affect several hardware generations. The exported `base907c` function table is reused by `base917c`, so its behavior must remain suitable for both.

## Test/Build Signals
Compile signals include all versioned base implementations agreeing on shared helper signatures. Runtime signals include successful construction and atomic commit behavior for primary planes on all class variants.
