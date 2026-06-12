# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vega20_ih.h

## Purpose

`vega20_ih.h` is the public header for the Vega20 interrupt handler IP block implementation. It exposes the IH lifecycle function table and IP block descriptor defined in `vega20_ih.c` so that AMDGPU device setup code can register and operate the Vega20 IH block.

## Important APIs/Data Structures

The header declares two external symbols:

- `extern const struct amd_ip_funcs vega20_ih_ip_funcs;`
- `extern const struct amdgpu_ip_block_version vega20_ih_ip_block;`

`vega20_ih_ip_funcs` is the lifecycle callback table for the IH block. `vega20_ih_ip_block` packages the block type, version, and callback table into an IP-block descriptor. The concrete structures are defined by AMDGPU core headers included by the translation units that use this header.

The file also provides the include guard `__VEGA20_IH_H__`.

## Control Flow

This header has no runtime control flow. Its compile-time flow is:

1. A consumer includes `vega20_ih.h`.
2. The include guard prevents duplicate declarations.
3. The consumer can reference `vega20_ih_ip_funcs` or `vega20_ih_ip_block`.
4. The linker resolves those symbols to the definitions in `vega20_ih.c`.

## Dependencies

The header does not include other files. It depends on the including C file having visible declarations for `struct amd_ip_funcs` and `struct amdgpu_ip_block_version`, normally through AMDGPU core headers such as `amdgpu.h` and related IP framework headers.

Its symbol declarations are tightly coupled to `vega20_ih.c`, where both objects are defined.

## Integration Points

The primary integration point is AMDGPU ASIC/IP block registration. Code that assembles the Vega20 IP block list can include this header and reference `vega20_ih_ip_block`. Code that needs the raw callback table can reference `vega20_ih_ip_funcs`.

Because the header does not expose helper functions or private register programming details, it keeps the implementation boundary narrow: external code sees only the IP-block descriptor and function table.

## Risks

- If a consumer includes this header without first including the AMDGPU type declarations, compilation can fail because the struct tags may be unknown in contexts that require more than incomplete type compatibility.
- Declaration/definition mismatches with `vega20_ih.c` would produce build or link errors.
- The header exposes global symbols but no versioning checks; incorrect use on a non-Vega20-compatible ASIC would be a higher-level integration bug.

## Test/Build Signals

- Build signal: all translation units including this header should compile with no unknown-type warnings or errors.
- Link signal: `vega20_ih_ip_funcs` and `vega20_ih_ip_block` must resolve exactly once from `vega20_ih.c`.
- Integration signal: device/IP discovery should be able to install the Vega20 IH block and invoke the lifecycle callbacks through the exported descriptor.
