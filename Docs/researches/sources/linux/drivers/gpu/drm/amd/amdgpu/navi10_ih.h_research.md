# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/navi10_ih.h

## Purpose

`navi10_ih.h` is the public header for the Navi10 AMDGPU interrupt handler IP block. It declares the IP block version object implemented by `navi10_ih.c`.

## Important APIs/Data Structures

- `extern const struct amdgpu_ip_block_version navi10_ih_ip_block` is the sole exported symbol declared here.
- The header guard `__NAVI10_IH_H__` prevents duplicate inclusion.
- The declared IP block carries IH type, version 5.0.0, and lifecycle function pointers in the implementation file.

## Control Flow

This header has no executable control flow. It allows AMDGPU device initialization code to reference `navi10_ih_ip_block`, after which the common IP-block manager calls the lifecycle callbacks defined in `navi10_ih.c`.

## Dependencies

- Depends on a visible declaration of `struct amdgpu_ip_block_version` from AMDGPU core headers in translation units that include it.
- The implementation behind the declaration depends on SOC15/Navi OSSSYS registers, AMDGPU IH helpers, NBIO, PSP, and PCI support.

## Integration Points

- Included by `navi10_ih.c` to pair the declaration with its definition.
- Included by Navi ASIC/IP registration code that adds the IH block to a device's IP block list.
- Indirectly supports mailbox users such as Navi MXGPU because mailbox interrupts are delivered through the IH infrastructure exposed by this IP block.

## Risks

- The header intentionally exposes only the IP block object. Any code needing lower-level IH helpers cannot obtain them from this header and should use common AMDGPU IH abstractions instead.
- Incorrect use without AMDGPU core type declarations can cause compile errors for the incomplete `struct amdgpu_ip_block_version` type.
- Version binding is fixed by the implementation object, so using this declaration for non-Navi10-compatible IH hardware would select the wrong lifecycle logic.

## Test/Build Signals

- Compile checks should ensure translation units include AMDGPU core definitions before or alongside this header.
- Device initialization tests should confirm the referenced `navi10_ih_ip_block` links correctly and is selected only for compatible Navi IH hardware.
- Runtime signals are provided by the implementation file's IH initialization, interrupt delivery, suspend/resume, and clockgating behavior rather than by this header itself.
