# Research: sources/linux/include/linux/agp_backend.h

## Purpose
This header declares the AGP backend interface for bridge discovery, aperture information, AGP memory allocation, binding, and backend acquisition.

## Important APIs/Data Structures
It defines `enum chipset_type`, `struct agp_version`, `struct agp_kern_info`, opaque `struct agp_bridge_data`, and `struct agp_memory`. Public globals include `agp_bridge`, `agp_bridges`, and `agp_find_bridge`. APIs allocate/free AGP memory, copy bridge info, bind/unbind memory, enable AGP mode, and acquire/release backends.

## Control Flow
Frontend or driver code acquires an AGP bridge for a PCI device, queries aperture info, allocates memory pages, binds them into the aperture, later unbinds/frees them, and releases the backend.

## Dependencies
It depends on Linux lists, PCI devices, pages, scatterlists, vm operations, and AGP bridge implementation elsewhere.

## Integration Points
AGPGART frontend and legacy graphics drivers interact through this backend API.

## Risks
AGP memory binding state, scatterlist/DMA mapping, and aperture offsets must stay consistent. The header exposes global bridge state, so lifetime and locking are implementation-sensitive.

## Test/Build Signals
Build signals come from AGP backend/frontend drivers. Runtime signals include successful bridge acquisition, aperture mapping, memory bind/unbind, and cleanup under graphics workloads.
