# Research: sources/linux/drivers/gpu/drm/vboxvideo/vbox_hgsmi.c

## Purpose
Implements low-level HGSMI command buffer allocation, checksum generation, submission, and freeing for the VirtualBox graphics protocol.

## Important APIs/Data Structures
- `hgsmi_buffer_alloc()` allocates from the guest `gen_pool`, writes header/tail metadata, and returns the payload pointer.
- `hgsmi_buffer_free()` releases a buffer using the size stored in the header.
- `hgsmi_buffer_submit()` writes the physical command offset to the HGSMI guest IO port and executes a memory barrier.

## Control Flow
- Allocation reserves header + payload + tail, computes the host-required hash over offset/header/tail, and presents only the payload area to callers.
- Submission converts the virtual payload address back to pool physical offset minus the header and notifies the host via `outl()`.

## Dependencies
- Depends on `gen_pool_dma_alloc`, VirtualBox VBE/HGSMI IO ports, and header/tail layouts from `hgsmi_defs.h`.

## Integration Points
- All higher-level HGSMI/VBVA helpers allocate and submit through this file.

## Risks
- Checksum uses the allocation offset and exact packed header/tail bytes; any mismatch causes host-side rejection.
- Submission assumes the host may mutate memory, so the memory barrier is part of correctness.

## Test/Build Signals
- Runtime signal is successful host processing of commands such as config queries and mode updates.
