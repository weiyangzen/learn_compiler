# Research: sources/linux/include/uapi/misc/fastrpc.h

## Purpose
Defines the Qualcomm FastRPC user-space ioctl ABI for invoking remote DSP procedures and managing DMA/memory mappings.

## Important APIs/data structures
Exports FastRPC ioctl numbers for DMA allocation/free, invoke, attach/create, mmap/munmap, static create, memory map/unmap, and DSP info. Structures include invoke args, invoke request, init create variants, DMA allocation, mmap/munmap, memory map/unmap, and capability query.

## Control flow
A client attaches or creates a remote process context, allocates or maps buffers, builds invoke argument arrays, issues an invoke ioctl, and later unmaps/frees resources or queries DSP capabilities.

## Dependencies
Includes `linux/types.h`.

## Integration points
Used by Android/Linux user-space DSP clients, Qualcomm FastRPC kernel drivers, remoteproc/DSP services, and multimedia/AI workloads.

## Risks
User pointers, file descriptors, DMA attributes, and remote handles are security-sensitive. Size/flag validation is essential to avoid memory exposure across CPU/DSP boundaries.

## Test/build signals
Signals include ioctl ABI compilation, DSP attach/create smoke tests, DMA allocation/map/unmap, simple remote invocation, and invalid pointer/size rejection tests.
