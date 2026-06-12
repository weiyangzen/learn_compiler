# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/iceland_ih.h

## Purpose
This header declares the Iceland IH IP block descriptor used by AMDGPU ASIC setup.

## Important APIs/Data Structures
The single exported symbol is `iceland_ih_ip_block`, a `const struct amdgpu_ip_block_version` implemented in `iceland_ih.c`. It identifies the interrupt handler block and its lifecycle callbacks.

## Control Flow
There is no runtime logic. Include guards protect the extern declaration, and execution reaches the implementation only after the descriptor is installed in a device IP block list.

## Dependencies
The declaration depends on AMDGPU core visibility for `struct amdgpu_ip_block_version`. The header does not include a core AMDGPU header, matching local generation-header style.

## Integration Points
ASIC setup includes this header to bind the VI/Iceland interrupt handler. The selected descriptor drives IRQ domain creation, IH ring allocation, hardware interrupt enablement, vector decoding, suspend/resume, and reset callbacks.

## Risks
Risk is limited to declaration/definition mismatch or selecting this IH block for hardware with a different interrupt vector layout or register set.

## Test/Build Signals
Compile and link success should resolve `iceland_ih_ip_block`. Runtime validation is successful IH initialization and interrupt delivery through the AMDGPU IRQ dispatcher.
