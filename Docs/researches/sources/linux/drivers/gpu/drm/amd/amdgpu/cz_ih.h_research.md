# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/cz_ih.h

## Purpose

`cz_ih.h` is the public header for the Carrizo interrupt-handler IP block implementation. It exposes the IP-block version descriptor so the AMDGPU ASIC setup code can register the CZ IH block in the device's IP block list.

The file intentionally contains no implementation details; those live in `cz_ih.c`.

## Important APIs And Data Structures

The only API is:

- `extern const struct amdgpu_ip_block_version cz_ih_ip_block;`

The referenced `struct amdgpu_ip_block_version` describes the IH block type, version, and callback table implemented in `cz_ih.c`.

The header uses the include guard `__CZ_IH_H__`.

## Control Flow

There is no control flow in this header. Including code gains access to the `cz_ih_ip_block` declaration, then the AMDGPU device/IP discovery path can reference that object when constructing the list of IP blocks to initialize.

Runtime behavior is controlled by the callback table stored in the object, not by this header.

## Dependencies

The header assumes `struct amdgpu_ip_block_version` is declared before or by the including context. It does not include `amdgpu.h` itself, so consumers must include the appropriate AMDGPU declarations elsewhere.

It has no Linux subsystem dependencies beyond the type declaration required for the extern.

## Integration Points

The direct integration point is ASIC setup code that includes this header and adds `cz_ih_ip_block` to an AMDGPU device's IP block array. Once registered, the common AMDGPU IP lifecycle calls into the functions defined in `cz_ih.c`.

The header also gives other CZ/VI platform code a stable symbol name without exposing register programming details.

## Risks

The main risk is declaration drift. If the definition in `cz_ih.c` changes type or visibility, this extern must remain consistent.

Because the header does not include the type definition, include ordering matters. A source file that includes only this header without a prior declaration of `struct amdgpu_ip_block_version` would fail to compile.

## Test And Build Signals

Build signals include successful compilation of ASIC setup files that include this header and link against the `cz_ih_ip_block` definition from `cz_ih.c`.

Runtime validation is indirect: if the IP block is registered correctly, AMDGPU initialization should invoke the CZ IH early/software/hardware callbacks and establish interrupt processing. Missing linkage or wrong registration would appear as build/link errors or absent IH initialization at probe time.
